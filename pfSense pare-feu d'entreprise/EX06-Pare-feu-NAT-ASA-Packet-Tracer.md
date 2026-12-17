# Exercice 6 — Reconstruction méthodique ASA + NAT (Cisco Packet Tracer)

**Date :** 17/12/2026
**Statut : ✅ terminé — les 6 étapes de la roadmap sont validées.**
**Contexte :** remplace [[EX05-NAT-Sortant-Overload-Packet-Tracer|Exercice 5]], abandonné après plusieurs oublis dus à un manque de structure. Reconstruction complète avec de nouveaux appareils (`ASA0`, `Router1`, `Cloud0`), en suivant une vraie méthode professionnelle : voir la roadmap préparée avant de commencer, dans `Cours/méthodologie Claude/roadmap-EX06.md`.

[[05 - Pare-feux d'entreprise|📘 Cours associé : Pare-feux d'entreprise]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3]] · [[EX05-NAT-Sortant-Overload-Packet-Tracer|Exercice 5 (abandonné)]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

## Objectif

Reconstruire proprement l'architecture pare-feu (réseau interne protégé par un ASA, lui-même relié à un routeur simulant le FAI), en respectant un ordre rigoureux (physique, adressage, routage, connectivité de base, puis seulement la fonctionnalité visée), pour éviter les oublis rencontrés dans les exercices précédents.

## Architecture

```
Cloud0 ↔ Router1 (1941, simule le FAI) ↔ ASA0 (5505) ↔ Router0 ↔ réseau 1 + réseau 2
```

- `Router0` (déjà en place depuis le début, réseau 1 et réseau 2 inchangés sur `Gig0/0`/`Gig0/1`).
- Nouveau 3ᵉ port sur `Router0` via le module **HWIC-4ESW** déjà installé depuis l'exercice 3 (vérifié avant tout câblage, pas besoin d'en remonter un).

## Déroulé, étape par étape (suivi de la roadmap)

### Étape 0 — Inventaire des interfaces disponibles

- `Router0` : `Gig0/0`/`Gig0/1` déjà occupés → module HWIC-4ESW retrouvé toujours installé dans l'onglet Physical (pas besoin d'en ajouter un nouveau, juste de câbler dessus).
- `ASA0`, `Router1` : neufs, aucune contrainte.

### Étape 1 — Câblage complet

- `Router0` (`FastEthernet0/1/0`) ↔ ASA (`Ethernet0/1`)
- ASA (`Ethernet0/2`) ↔ `Router1` (`GigabitEthernet0/0`)
- `Router1` (`GigabitEthernet0/1`) ↔ `Cloud0` (`Ethernet6`)

### Étape 2 — Adressage complet

**`Router0`**, port switch (HWIC) : passer par une interface Vlan virtuelle, comme en exercice 3.
```
interface Vlan2
 ip address 192.168.10.65 255.255.255.252
 no shutdown
interface FastEthernet0/1/0
 switchport access vlan 2
 no shutdown
```

**ASA** : découverte au passage que tout nouvel ASA 5505 dans Packet Tracer arrive avec une config d'usine par défaut (`Vlan1`=inside/100, `Vlan2`=outside/0, `Ethernet0/0` déjà rattaché au Vlan2). Plutôt que de tout recréer, réutilisation de ces Vlan existants, juste en corrigeant leurs IP et en rattachant les bons ports physiques (ceux réellement câblés) :
```
interface Vlan1
 nameif inside
 security-level 100
 ip address 192.168.10.66 255.255.255.252
interface Vlan2
 nameif outside
 security-level 0
 ip address 203.0.113.1 255.255.255.252
interface Ethernet0/1
 switchport access vlan 1
 no shutdown
interface Ethernet0/2
 switchport access vlan 2
 no shutdown
```

**`Router1`** : ports onboard classiques (pas de switchport ici, contrairement à `Router0`/ASA), IP directement sur l'interface :
```
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.252
 no shutdown
```
*(Son interface `Vlan1` par défaut reste sans IP et inutilisée : elle ne sert que s'il y avait des ports switch à router entre eux, ce qui n'est pas le cas ici.)*

### Étape 3 — Routage complet

```
Router0(config)# ip route 0.0.0.0 0.0.0.0 192.168.10.66

ciscoasa(config)# route inside 192.168.10.0 255.255.255.192 192.168.10.65
ciscoasa(config)# route outside 0.0.0.0 0.0.0.0 203.0.113.2

Router1(config)# ip route 192.168.10.0 255.255.255.192 203.0.113.1
```

### Étape 4 — Test de connectivité de base

Premier ping (PC interne → `203.0.113.2`) : part bien, arrive jusqu'à `Router1`, mais la réponse est bloquée en revenant à l'ASA. Diagnostic via le simulateur : *"The ASA does not allow any traffic from a lower security interface to a higher security interface unless it is explicitly permitted by an extended access list."* Même cause qu'en exercice 3 : l'ASA ne suit pas automatiquement les conversations ICMP, donc le retour est traité comme un nouveau flux non sollicité venant de l'extérieur.

**Correction appliquée :**
```
ciscoasa(config)# access-list OUTSIDE-IN extended permit icmp any any echo-reply
ciscoasa(config)# access-group OUTSIDE-IN in interface outside
```

✅ Ping réussi.

**Pourquoi `echo-reply` précisément, et pas `permit icmp any any` :**

Une ACL doit toujours autoriser le strict minimum nécessaire, jamais plus large "pour que ça marche". Ici, le besoin réel est : laisser **revenir** la réponse à un ping parti de l'intérieur, pas laisser entrer n'importe quel trafic ICMP.
- `echo-reply` = type de message ICMP envoyé uniquement en réponse à un `echo-request` (une requête de ping). Un appareil ne l'envoie jamais de sa propre initiative.
- Si on avait autorisé `permit icmp any any` (tout l'ICMP, sans préciser le type), ça aurait aussi laissé entrer un `echo-request` tout neuf, initié depuis l'extérieur — c'est-à-dire que n'importe qui dehors aurait pu pinguer directement les machines du réseau interne, cassant complètement le deny-all qui est tout l'intérêt de l'ASA. (C'est exactement l'erreur commise puis corrigée dans l'exercice 3.)
- En limitant à `echo-reply`, seule une réponse à une connexion **déjà initiée depuis l'intérieur** peut entrer. Une requête neuve venant de dehors reste bloquée par le deny-all implicite, intact.

**Vérification de la sécurité :** ping lancé depuis `Router1` directement vers une IP interne (ex. `192.168.10.2`) → échec, comme attendu. Le deny-all fonctionne toujours malgré l'ACL de retour.

### Étape 5 — NAT sortant dynamique (overload / PAT)

Objectif initial de l'exercice 5 abandonné, repris ici avec méthode : cacher les adresses du réseau interne derrière une seule adresse publique quand elles sortent vers l'extérieur.

**Choix du device :** `Router1` (le routeur FAI), pas l'ASA. C'est lui qui fait la jonction entre le réseau de l'ASA (`203.0.113.0/30`) et l'extérieur simulé (`Cloud0` / `198.51.100.0/30`) — c'est donc l'endroit logique pour la translation dans l'architecture de cet exercice.

```
Router1(config)# interface GigabitEthernet0/0
Router1(config-if)# ip nat inside
Router1(config-if)# exit
Router1(config)# interface GigabitEthernet0/1
Router1(config-if)# ip nat outside
Router1(config-if)# exit
Router1(config)# access-list 1 permit 192.168.10.0 0.0.0.63
Router1(config)# ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

- `ip nat inside` / `ip nat outside` : désignent le sens de la translation (`Gi0/0` = côté réseau à cacher, `Gi0/1` = côté sortie).
- `access-list 1` : définit **quoi** translater — ici uniquement le réseau interne réel (`192.168.10.0/26`, masque wildcard `0.0.0.63`), pas le lien point-à-point `203.0.113.0/30` qui n'a pas besoin d'être masqué.
- `overload` : active le PAT (Port Address Translation) — plusieurs machines internes partagent la même IP publique (`198.51.100.1`, l'IP de `Gi0/1`), chacune distinguée par un numéro de port différent.

**Piège de test rencontré :** un premier test par ping vers `198.51.100.1` (l'IP de `Router1` lui-même) a donné une table de translation vide (`show ip nat statistics` : 0 hit, 0 miss), alors que le ping fonctionnait. Explication : le NAT ne s'applique qu'au trafic **transféré** d'une interface vers une autre — un ping dont la destination est l'interface du routeur lui-même s'arrête sur le routeur et n'est jamais soumis à la translation.

**Correction du test :** remplacement de `Cloud0` par un PC branché directement sur `Router1` (`GigabitEthernet0/1`), adressé en `198.51.100.2/30`, passerelle `198.51.100.1` — pour simuler un hôte réellement situé au-delà du routeur. Un ping depuis un PC interne vers ce PC a alors transité correctement par `Router1`, confirmé par :
```
Router#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 198.51.100.1:14   192.168.10.3:14    198.51.100.2:14    198.51.100.2:14
icmp 198.51.100.1:15   192.168.10.3:15    198.51.100.2:15    198.51.100.2:15
...
```
L'adresse interne réelle (`192.168.10.3`) n'apparaît que côté "Inside local" ; vue de l'extérieur ("Outside"), seule `198.51.100.1` existe — la translation fonctionne comme attendu. (Premier ping en timeout, le temps de la résolution ARP — comportement normal déjà rencontré dans les exercices précédents.)

### Étape 6 — Vérification finale

Test en sens inverse : ping depuis le PC externe (`198.51.100.2`) directement vers l'IP interne réelle (`192.168.10.3`), sans passer par l'adresse publique `198.51.100.1`.

**Résultat : échec**, bloqué au niveau de l'ASA (deny-all toujours actif, voir étape 4).

**Deux remarques de sécurité notées pendant ce test :**
- `Router1` **laisse passer** cette tentative sans la bloquer lui-même : il ne fait que du routage et du NAT, aucune fonction de filtrage. C'est l'ASA, et seulement l'ASA, qui assure la sécurité ici. Bon réflexe à garder : ne pas confondre "le trafic traverse un routeur" avec "le routeur protège quelque chose" — un routeur FAI ou de transit n'a normalement aucune raison de filtrer, ce rôle est réservé au pare-feu.
- La table `show ip nat translations` ne montre que les translations créées par du trafic **sortant** (initié depuis l'intérieur) ; rien n'apparaît pour cette tentative entrante. Ça illustre une protection supplémentaire, indépendante de l'ASA : sans entrée de translation existante, le NAT overload n'a de toute façon aucune correspondance à utiliser pour transmettre un paquet non sollicité vers une IP interne — une deuxième barrière, en plus du deny-all de l'ASA (défense en profondeur).

✅ Exercice terminé : réseau interne fonctionnel, pare-feu ASA avec deny-all + retour ICMP contrôlé, NAT overload sortant opérationnel et vérifié des deux côtés.

## Voir aussi

- [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3 — première version de l'architecture ASA]]
- [[EX05-NAT-Sortant-Overload-Packet-Tracer|Exercice 5 — abandonné]]
- [[05 - Pare-feux d'entreprise|Cours — Pare-feux d'entreprise]]
- [[Idées-exercices-Cisco-Packet-Tracer]]
- [[Index - Réseau]] · [[Roadmap - Réseau]]
