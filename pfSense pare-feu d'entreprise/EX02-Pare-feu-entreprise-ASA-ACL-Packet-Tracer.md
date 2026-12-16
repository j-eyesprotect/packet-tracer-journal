# Exercice 2 — Pare-feux d'entreprise, Cisco ASA 5505 (Cisco Packet Tracer)

**Date :** 16/12/2026
**Statut : ⏹️ abandonné.** Architecture revue en cours de session — voir [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3]] pour la suite retenue. Conservé tel quel comme trace de la réflexion (voir "Limite assumée de ce montage" plus bas, qui explique précisément pourquoi ce montage a été abandonné).
**Contexte :** suite de [[EX01-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 1]] (réseau "extérieur" construit, lien série adressé et fonctionnel entre `Router0` et le routeur qui simule le FAI, désormais nommé **`Routeur-FAI`**).

[[05 - Pare-feux d'entreprise|📘 Cours associé : Pare-feux d'entreprise]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[EX01-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 1]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

## Objectif

Brancher un Cisco ASA 5505 et observer qu'il bloque par défaut tout trafic entrant depuis son interface "outside" sans aucune règle écrite (chapitres 1 et 3 du cours : pare-feu dédié vs UFW, deny-all par défaut).

## Décision d'architecture

**Constat de départ :** l'ASA 5505 dans Packet Tracer n'a que des ports Ethernet (pas de slot pour module série). Il ne peut donc pas prendre la place du lien série déjà construit entre `Router0` et `Routeur-FAI`.

**Options envisagées :**
1. Remplacer `Router0` par l'ASA → éliminé : le lien vers `Routeur-FAI` est en série, incompatible avec l'ASA.
2. Insérer l'ASA entre `Router0` et `Routeur-FAI` → éliminé, même problème (tronçon série).
3. **Retenu :** insérer l'ASA entre `Router0` et un des deux LAN, en Ethernet. `Router0` garde intact son rôle de passerelle WAN (lien série vers `Routeur-FAI`, inchangé). L'ASA devient un deuxième point de filtrage juste avant l'entrée dans ce LAN.

**Réseau choisi :** réseau 2 (PC2-PC5, pas de serveur dessus) — plus simple à tester, aucun risque pour le DHCP du réseau 1.

**Limite assumée de ce montage :** avec l'ASA posé seulement entre `Router0` et le réseau 2, le réseau 1 (serveur DHCP + PC0/PC1) reste exposé directement derrière `Router0`, sans ce filtrage supplémentaire. Ce n'est pas l'architecture idéale d'une vraie entreprise (normalement, un seul pare-feu au point d'entrée protège tout le réseau interne) — c'est un compromis dû à la contrainte Ethernet-only de l'ASA dans Packet Tracer, accepté pour cet exercice dont l'objectif est de manipuler le comportement de l'ASA, pas de livrer une architecture complète. Piste notée pour un exercice futur plus abouti.

## Déroulé et étapes

### 1. Recherche de l'ASA 5505 dans Packet Tracer

Trouvé dans la barre du bas : Network Devices → **Security**. Modèle `5505` glissé sur le canevas.

### 2. Vérification des interfaces de l'ASA

Confirmé : uniquement des ports **Ethernet**, aucun slot pour module série — d'où la décision d'architecture ci-dessus.

### 3. Accès CLI de l'ASA

Mot de passe `enable` demandé par défaut sur un ASA neuf sorti du catalogue : il suffit d'appuyer sur **Entrée** sans rien taper (champ vide par défaut). Point de vigilance : une fois dans le prompt `ciscoasa#` (déjà en mode privilégié), retaper `enable` renvoie une erreur `% Invalid input` — normal, ce n'est pas un blocage, juste une commande qui n'a plus de sens à ce niveau.

### 4. Recâblage

- Câble débranché entre `Router0` (`GigabitEthernet0/1`) et le switch du réseau 2.
- `GigabitEthernet0/1` de `Router0` → `Ethernet0/0` de l'ASA (côté **outside**).
- `Ethernet0/1` de l'ASA → switch du réseau 2 (côté **inside**).

✅ Câblage confirmé conforme au schéma (topologie vérifiée visuellement).

### 5. Nouveau sous-réseau de transit Router0 ↔ ASA

`GigabitEthernet0/1` de `Router0` n'est plus directement collé au réseau 2 — il regarde maintenant l'interface outside de l'ASA. Un nouveau sous-réseau dédié à ce segment a été créé, dans la continuité du découpage VLSM existant (`.0/27` et `.32/27` déjà utilisés) : **`192.168.10.64/30`**.

- `Router0` (`Gig0/1`) : `192.168.10.65/30` — ✅ configuré et vérifié (`up/up` dans `show ip interface brief`).
- ASA (interface outside) : `192.168.10.66/30` — à faire (voir point 6, bloqué sur une étape intermédiaire).

L'ancienne adresse de passerelle du réseau 2 (`192.168.10.33/27`) est conservée mais déplacée sur l'interface **inside** de l'ASA, pour ne pas casser le pool DHCP existant qui pointe dessus.

### 6. Découverte — ASA 5505 : les ports physiques sont des ports de switch

Première tentative : `nameif`/`security-level`/`ip address` directement sur les interfaces physiques (`Ethernet0/0`, `Ethernet0/1`) → erreur `This command can only be configured on VLAN interfaces`.

**Explication :** contrairement aux modèles ASA plus gros (5510+), le 5505 a des ports Ethernet physiques qui sont en réalité des **ports de switch intégré**, pas des interfaces routées directement. Il faut créer des interfaces **VLAN** virtuelles (qui portent `nameif`/`security-level`/IP), puis rattacher chaque port physique à son VLAN avec `switchport access vlan X`.

**Syntaxe correcte :**
```
interface Vlan1
 nameif inside
 security-level 100
 ip address 192.168.10.33 255.255.255.224

interface Vlan2
 nameif outside
 security-level 0
 ip address 192.168.10.66 255.255.255.252

interface Ethernet0/1
 switchport access vlan 1
 no shutdown

interface Ethernet0/0
 switchport access vlan 2
 no shutdown
```

### 7. Blocage en cours — mauvaise IP sur Vlan1 (inside)

En configurant `Vlan1` : adresse tapée `192.168.10.63` au lieu de `192.168.10.33`. `.63` est en réalité l'adresse de **broadcast** du réseau `.32/27`, pas une adresse utilisable — d'où l'avertissement `Interface address is not on same subnet as DHCP pool` et le nettoyage des bindings DHCP internes de l'ASA (service DHCP propre à l'ASA, différent du serveur DHCP Packet Tracer utilisé par ailleurs — sans conséquence ici).

**⏸️ Pause ici.** À la reprise : corriger avec `ip address 192.168.10.33 255.255.255.224` sur `Vlan1`, puis continuer `Vlan2` et le rattachement des ports physiques (voir syntaxe complète au point 6).

## Suite (à faire)

- Corriger l'adresse sur `Vlan1` (`.33`, pas `.63`).
- Terminer la configuration de `Vlan2` (outside) et rattacher les deux ports physiques à leurs VLAN respectifs.
- Vérifier avec `show interface ip brief` sur l'ASA.
- Observer le comportement deny-all par défaut de l'ASA côté outside (chapitres 1 et 3).
- Vérifier que les PC du réseau 2 retrouvent bien leur passerelle/IP via DHCP à travers l'ASA.

## Voir aussi

- [[EX01-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 1 — construction du réseau "extérieur"]]
- [[05 - Pare-feux d'entreprise|Cours — Pare-feux d'entreprise]]
- [[Idées-exercices-Cisco-Packet-Tracer]]
- [[Index - Réseau]] · [[Roadmap - Réseau]]
