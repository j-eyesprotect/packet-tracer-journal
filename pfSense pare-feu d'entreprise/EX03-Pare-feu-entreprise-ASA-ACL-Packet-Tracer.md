# Exercice 3 — Pare-feux d'entreprise, architecture révisée (Cisco Packet Tracer)

**Date :** 16/12/2026
**Statut : en cours.**
**Contexte :** remplace [[EX02-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 2]], abandonné en cours de route. Idée venue de Fatal_Rat : repositionner l'ASA pour qu'il protège **tout** le réseau interne, pas seulement un des deux LAN. Reprend l'acquis de [[EX01-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 1]] (réseau "extérieur" et lien série vers `Routeur-FAI`) — **sauf le lien série lui-même, abandonné dans ce montage** (voir plus bas).

[[05 - Pare-feux d'entreprise|📘 Cours associé : Pare-feux d'entreprise]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[EX01-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 1]] · [[EX02-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 2 (abandonné)]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

## Objectif

Repositionner l'ASA comme **point de passage unique** entre Internet et tout le réseau interne (réseau 1 ET réseau 2), au lieu de ne protéger qu'un seul des deux LAN (limite identifiée dans l'exercice 2 abandonné).

## Architecture retenue (finale)

```
Cloud-PT → Router4 (1941, simule le FAI) → ASA 5505 (outside/inside) → Router0 → réseau 1 + réseau 2
```

Tout en Ethernet, aucun lien série dans cette version — simplification décidée en cours de route : pas besoin d'un routeur-pont supplémentaire, `Router4` (le nouveau routeur ajouté) a directement un port Ethernet libre vers `Cloud-PT` et un autre vers l'ASA. Le lien série construit en exercice 1 reste un acquis documenté, juste non réutilisé ici.

- `Cloud-PT` (`Cloud0`) → `Router4` (`Gig0/0`) : simule Internet.
- `Router4` (`Gig0/1`) → ASA (`Ethernet0/1`, **outside**) : `203.0.113.0/30`.
- ASA (`Ethernet0/0`, **inside**) → `Router0` (`FastEthernet0/0/0`, nouveau port HWIC-4ESW) : `192.168.10.64/30`.
- `Router0` : inchangé pour le reste, dispatch `Gig0/0` → réseau 1, `Gig0/1` → réseau 2.

## Déroulé et étapes

### 1. Fausse piste — ajout d'un routeur-pont inutile

Tentative initiale : ajouter un second routeur entre `Routeur-FAI` et l'ASA pour faire la jonction série/Ethernet. Source de confusion importante (plusieurs allers-retours). **Corrigé** : un seul routeur suffit (`Router4`), avec ses deux ports Ethernet onboard — un vers `Cloud-PT`, un vers l'ASA. Pas besoin de module série du tout dans cette version.

### 2. Câblage final

- `Cloud0` (`Eth6`) → `Router4` (`Gig0/0`).
- `Router4` (`Gig0/1`) → ASA (`Ethernet0/1`).
- ASA (`Ethernet0/0`) → `Router0` (`FastEthernet0/0/0`).
- `Router0` inchangé pour réseau 1 (`Gig0/0`) et réseau 2 (`Gig0/1`).

✅ Câblage conforme au schéma.

### 3. Configuration ASA — interface outside (Vlan2)

```
interface Vlan2
 nameif outside
 security-level 0
 ip address 203.0.113.1 255.255.255.252
interface Ethernet0/1
 switchport access vlan 2
 no shutdown
```
✅ Fait, confirmé par `show interface ip brief` (`Vlan2` up/up, IP correcte).

### 4. Configuration ASA — interface inside (Vlan1)

```
interface Vlan1
 nameif inside
 security-level 100
 ip address 192.168.10.66 255.255.255.252
interface Ethernet0/0
 switchport access vlan 1
 no shutdown
```
✅ Fait. Note en cours de route : un message `%LINEPROTO-5-UPDOWN: ... Vlan1 ... down` est apparu juste après le rattachement d'`Ethernet0/1` au Vlan2 — normal, informationnel, pas une erreur (Vlan1 n'avait alors encore aucun port actif dessus).

### 5. Découverte — HWIC-4ESW sur `Router0` : même piège que l'ASA

Tentative initiale : `ip address` directement sur `FastEthernet0/0/0` (le port du module HWIC-4ESW) → `% Invalid input detected`. **Cause :** comme les ports physiques de l'ASA 5505, les ports d'un module HWIC-4ESW sont des ports de **switch**, pas routés directement. Même solution que sur l'ASA : passer par une interface `Vlan` virtuelle.

**Correction appliquée** (nouveau VLAN `10`, pour ne pas toucher au `Vlan1` déjà présent sur `Router0` depuis le début, sans rapport) :
```
interface Vlan10
 ip address 192.168.10.65 255.255.255.252
 no shutdown
interface fastEthernet 0/0/0
 switchport access vlan 10
 no shutdown
```
*(Sur un routeur IOS, pas de `nameif`/`security-level` — ces notions sont propres à l'ASA.)*

**Point de vigilance relevé en même temps :** sur un routeur IOS, la commande de vérification est `show ip interface brief` (ordre des mots inversé par rapport à l'ASA, qui utilise `show interface ip brief`).

✅ Résultat (`show ip interface brief` sur `Router0`) :
```
GigabitEthernet0/0     192.168.10.1    YES NVRAM  up        up
GigabitEthernet0/1     192.168.10.33   YES NVRAM  up        up
FastEthernet0/0/0      unassigned      YES unset  up        up
Vlan1                  unassigned      YES NVRAM  administratively down down
Vlan10                 192.168.10.65   YES manual up        up
```

### 6. Oubli — configuration inside (Vlan1) de l'ASA non faite

Le bloc de commandes `Vlan1`/`nameif inside` avait été transmis en même temps que le bloc `Router0`, mais seul celui de `Router0` a été exécuté — l'ASA est resté avec `Vlan1` sans IP (`unassigned`). D'où l'échec du premier test de ping. Repéré via la méthode de diagnostic du cours (interface → adresse → connectivité, des deux côtés du lien). Corrigé : `Vlan1` configuré (`192.168.10.66/30`).

**✅ Test de connectivité `Router0` ↔ ASA (inside) :** `ping 192.168.10.66` depuis `Router0` → succès 100% (5/5).

**✅ Test de connectivité ASA ↔ `Router4` (outside) :** `ping 203.0.113.2` depuis l'ASA → succès 80% (4/5 ; le seul paquet perdu est le délai normal de résolution ARP sur le tout premier ping entre deux adresses qui ne se connaissent pas encore).

**Chaîne complète maintenant fonctionnelle de bout en bout** : `Router0` ↔ ASA (inside) ✅, ASA ↔ `Router4` (outside) ✅.

## Suite (à faire)

- Vérifier que les PC des deux réseaux retrouvent bien leur passerelle/connectivité habituelle (rien ne devrait avoir changé pour eux).
- Observer le comportement deny-all par défaut de l'ASA côté outside (chapitres 1 et 3) : tenter une connexion initiée depuis `Router4`/l'extérieur vers l'intérieur, et confirmer qu'elle échoue sans règle explicite, pendant qu'une connexion initiée depuis l'intérieur vers l'extérieur fonctionne (comportement stateful, chapitre 4).

## Voir aussi

- [[EX01-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 1 — réseau "extérieur" et lien série]]
- [[EX02-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 2 — abandonné, mais contient la découverte ASA 5505/VLAN]]
- [[05 - Pare-feux d'entreprise|Cours — Pare-feux d'entreprise]]
- [[Idées-exercices-Cisco-Packet-Tracer]]
- [[Index - Réseau]] · [[Roadmap - Réseau]]
