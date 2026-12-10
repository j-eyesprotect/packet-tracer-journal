# Exercice VLSM — Packet Tracer

## Objectif

Mettre en pratique le VLSM (Variable Length Subnet Masking) vu en théorie : découper un bloc d'adresses `192.168.10.0/24` en deux sous-réseaux de tailles différentes, adaptées chacune au besoin réel d'un service, et valider la connectivité intra et inter-sous-réseaux sur une maquette Cisco Packet Tracer.

## Topologie

- 1 routeur (1941) — 2 interfaces GigabitEthernet utilisées, sans module additionnel
- 2 switches (2960), un par service
- 4 PC — 2 par service, pour valider la connectivité sans avoir à peupler tout le sous-réseau

```
PC1 --\                                  /-- PC3
       Switch Commerciaux --- Gig0/0  Routeur  Gig0/1 --- Switch Direction
PC2 --/                                  \-- PC4
```

## Besoins et calcul VLSM

| Service | Besoin (postes) | Bits machine min. | Préfixe | Taille de bloc |
|---|---|---|---|---|
| Commerciaux | 25 | 5 | /27 | 32 adresses |
| Direction | 6 | 3 | /29 | 8 adresses |

Allocation : toujours le plus gros bloc en premier, chaque bloc suivant démarrant juste après la fin du précédent — sinon on risque de se retrouver bloqué pour placer un gros bloc après un petit mal aligné.

| Service | Réseau | Broadcast | Plage utilisable | Masque décimal |
|---|---|---|---|---|
| Commerciaux | 192.168.10.0 | 192.168.10.31 | .1 – .30 | 255.255.255.224 |
| Direction | 192.168.10.32 | 192.168.10.39 | .33 – .38 | 255.255.255.248 |

Il reste de l'espace libre après `.39` jusqu'à `.255` — marge volontaire pour un futur service, sans tout redécouper.

## Adressage retenu

Passerelle = première adresse utilisable de chaque sous-réseau (convention, pas une obligation du VLSM).

| Appareil | IP | Masque | Passerelle |
|---|---|---|---|
| Gig0/0 (routeur) | 192.168.10.1 | 255.255.255.224 | — |
| Gig0/1 (routeur) | 192.168.10.33 | 255.255.255.248 | — |
| PC1 (Commerciaux) | 192.168.10.2 | 255.255.255.224 | 192.168.10.1 |
| PC2 (Commerciaux) | 192.168.10.3 | 255.255.255.224 | 192.168.10.1 |
| PC3 (Direction) | 192.168.10.34 | 255.255.255.248 | 192.168.10.33 |
| PC4 (Direction) | 192.168.10.35 | 255.255.255.248 | 192.168.10.33 |

Les switches n'ont pas besoin d'adresse IP : ils opèrent en couche 2, une IP ne serait utile que pour une administration à distance (hors périmètre ici).

## Problèmes rencontrés et résolus

### 1. Faute de frappe sur le nom d'interface

Commande tapée : `interface gigabyteEthernet 0/1` au lieu de `gigabitEthernet 0/1`. IOS a rejeté la commande (`Invalid input detected`), donc le contexte CLI est resté sur l'interface précédente (Gig0/0). Les commandes suivantes (`ip address`, `no shutdown`) se sont donc appliquées par erreur sur Gig0/0, qui s'est retrouvée avec l'adresse de Direction.

**Diagnostic** : `show ip interface brief` pour comparer l'état réel des interfaces à l'état attendu — a confirmé l'inversion.

**Résolution** : retour sur `interface gigabitEthernet 0/0` pour remettre la bonne adresse, puis configuration propre de `gigabitEthernet 0/1` (orthographe corrigée).

### 2. Confusion sur la réutilisation d'une adresse de passerelle

Tentative d'attribuer `.1` et `.33` à des PC, alors que ces adresses sont déjà utilisées par les interfaces du routeur. Elles font bien partie de la plage utilisable (pas des adresses réservées réseau/broadcast), mais une adresse IP ne peut être portée que par un seul appareil à la fois sur un même sous-réseau. Une fois la passerelle choisie par convention, le reste de la plage reste disponible pour les hôtes.

### 3. Premier ping inter-sous-réseaux sans réponse

Le tout premier `ping` entre un PC Commerciaux et un PC Direction a échoué (timeout). Comportement classique de Packet Tracer : le temps de résolution ARP fait échouer le tout premier paquet. Un second essai a immédiatement réussi — pas de problème de configuration.

## Validation finale

- Ping intra-sous-réseau (PC1 → PC2, PC3 → PC4) : OK
- Ping inter-sous-réseaux à travers le routeur (PC1 → PC3) : OK, sans configuration de routage supplémentaire — les deux réseaux étant directement connectés au routeur, celui-ci route entre eux par défaut.

VLSM validé en pratique : deux masques différents (`/27` et `/29`) dans le même bloc de départ, chacun dimensionné pour le besoin réel du service, avec connectivité complète.
