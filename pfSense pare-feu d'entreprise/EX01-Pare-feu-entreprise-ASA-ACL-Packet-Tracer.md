# Exercice 1 — Pare-feux d'entreprise, équivalent ASA/ACL (Cisco Packet Tracer)

**Date :** 16/12/2026
**Statut : ✅ terminé.**
**Contexte :** premier exercice de la série pare-feux d'entreprise, suite du cours pfSense. Nouvelle procédure d'accompagnement testée pour cet exercice : Claude guide sans donner les commandes, sauf si Fatal_Rat coince et les demande explicitement.

[[05 - Pare-feux d'entreprise|📘 Cours associé : Pare-feux d'entreprise]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[EX02-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 2 →]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

## Topologie de départ

Reprise de la topologie existante (même adressage que l'exercice DHCP/DNS) :
- `Router0` (Cisco 1941) :
  - `GigabitEthernet0/0` — `192.168.10.1` → réseau 1
  - `GigabitEthernet0/1` — `192.168.10.33` → réseau 2
- Réseau 1 : switch + PC0, PC1, Server0
- Réseau 2 : switch + PC2, PC3, PC4, PC5

## Objectif de cet exercice

Donner un vrai sens à la distinction WAN/LAN (chapitre 2 du cours) en ajoutant un troisième réseau qui simule "Internet", avant de brancher un Cisco ASA 5505 entre ce réseau et le LAN — équivalent conceptuel de pfSense dans Packet Tracer (chapitre 7 du cours : Packet Tracer ne simule pas pfSense directement, d'où le recours à l'ASA).

## Déroulé et étapes

### 1. Ajout du troisième réseau "Internet"

Ajout d'un second routeur au-dessus de `Router0`, relié à un `Cloud-PT` (simulant l'extérieur/Internet). Topologie validée dans son principe : un routeur séparé pour représenter le côté extérieur est une approche cohérente. Ce routeur sera nommé **`Routeur-FAI`** à partir de l'exercice 2.

### 2. Problème de câblage — mauvais port utilisé sur `Router0`

Premier branchement fait sur le port **AUX** de `Router0`. Identifié comme incorrect : l'AUX est un port de gestion (modem d'administration à distance), pas une interface réseau — il n'apparaît jamais dans `show ip interface brief` et ne peut pas transporter de trafic Ethernet. Câble débranché.

### 3. Constat — plus d'interface libre sur `Router0`

`show ip interface brief` initial :
```
GigabitEthernet0/0     192.168.10.1    YES manual up      up
GigabitEthernet0/1     192.168.10.33   YES manual up      up
Vlan1                  unassigned      YES unset  administratively down down
```
`Router0` (Cisco 1941) n'a que deux interfaces onboard, déjà toutes les deux occupées par les réseaux 1 et 2. Vérification en vue **Physical** : deux emplacements `eHWIC` vides sur le châssis.

### 4. Choix du module à installer

Modules disponibles dans le catalogue Packet Tracer : `HWIC-1GE-SFP`, `HWIC-2T`, `HWIC-4ESW`, `HWIC-8A`, `WIC-Cover`, `GLC-LH-SMD`.

Choix fait : liaison **série** entre `Router0` et le nouveau routeur "extérieur", plus réaliste d'un lien WAN d'entreprise vers un FAI qu'une liaison Ethernet. Module retenu : **HWIC-2T** (ajoute des ports série). Les autres modules écartés :
- `HWIC-1GE-SFP` + `GLC-LH-SMD` → Ethernet fibre, pas série.
- `HWIC-4ESW` → mini switch, pas une interface routée directement utile.
- `HWIC-8A` → ports asynchrones (modems/lignes téléphoniques), hors sujet.

### 5. Installation du module

- Sauvegarde de la config faite avant extinction du routeur (bonne pratique).
- Routeur éteint, `HWIC-2T` glissé dans un emplacement `eHWIC` vide, routeur rallumé.

**Résultat (`show ip interface brief`) :**
```
GigabitEthernet0/0     192.168.10.1    YES NVRAM  up        up
GigabitEthernet0/1     192.168.10.33   YES NVRAM  up        up
Serial0/1/0            unassigned      YES unset  down      down
Serial0/1/1            unassigned      YES unset  down      down
Vlan1                  unassigned      YES NVRAM  administratively down down
```
Deux nouvelles interfaces série disponibles : `Serial0/1/0` et `Serial0/1/1`. `Vlan1` confirmé comme hors sujet (interface de gestion, déjà vue sur l'exercice DHCP).

### 6. Mauvais routeur choisi pour le second nœud — remplacement du module

Le routeur "extérieur" posé au pif au départ ne proposait pas de module série compatible. Vérification en vue **Physical** : celui-ci accepte un **NM-2T** (Network Module, 2 ports série synchrones) — l'équivalent du HWIC-2T, pour une gamme de routeur plus ancienne utilisant des emplacements **NM** au lieu de **eHWIC**. Module installé (même procédure : sauvegarde, extinction, insertion, rallumage).

**Résultat (`show ip interface brief` sur le routeur "extérieur") :**
```
GigabitEthernet0/0/0   unassigned      YES unset  down      down
GigabitEthernet0/0/1   unassigned      YES unset  down      down
GigabitEthernet0/0/2   unassigned      YES unset  down      down
GigabitEthernet0/0/3   unassigned      YES unset  down      down
Serial0/1/0            unassigned      YES unset  up        up
Serial0/1/1            unassigned      YES unset  down      down
```
Les `GigabitEthernet0/0/x` sont les interfaces onboard de ce modèle, non utilisées pour cet exercice.

### 7. Câblage du lien série

Câble **Serial DCE** posé entre `Serial0/1/0` de `Router0` et `Serial0/1/0` du routeur "extérieur". Lien physiquement up/up des deux côtés dès le branchement (avant même tout adressage IP).

**Vérification DCE/DTE (`show controllers serial0/1/0` sur chaque routeur) :**
- `Router0` : côté **DCE**, horloge déjà présente (`clock rate` 2 000 000).
- Routeur "extérieur" : côté **DTE**, TX/RX clock bien détectée.

Lien série sain niveau 1/2, horloge déjà en place — pas besoin de configurer de `clock rate` manuellement.

### 8. Adressage du lien série et test de connectivité

IP attribuées sur `Serial0/1/0` des deux côtés (confusion initiale avec `ip helper-address`, vu pour le DHCP relay — ce n'est pas la bonne commande pour adresser une interface ; commandes données par Claude à ce stade, sur demande explicite) :
- `Router0` : `203.0.113.1 255.255.255.252`
- Routeur "extérieur" : `203.0.113.2 255.255.255.252`

**Test de connectivité (`ping`) :** succès dans les deux sens, 100% (5/5), aller-retour 3-8 ms.

**✅ Exercice 1 terminé** (voir [[Idées-exercices-Cisco-Packet-Tracer]]) : le réseau "extérieur" a désormais un vrai sens — WAN/LAN ne sont plus arbitraires (chapitre 2 du cours).

## Suite

Voir [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3]] : branchement du Cisco ASA 5505 en point de passage unique pour tout le réseau interne. (Un premier essai, [[EX02-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 2]], a été tenté puis abandonné en cours de route — contient quand même une découverte utile sur l'ASA 5505.)

## Voir aussi

- [[05 - Pare-feux d'entreprise|Cours — Pare-feux d'entreprise]]
- [[Idées-exercices-Cisco-Packet-Tracer]] — idée d'exercice dont celui-ci est issu
- [[Idees-Exercices-Labo]] — série équivalente avec un vrai pfSense, en labo VirtualBox
- [[Index - Réseau]] · [[Roadmap - Réseau]]
