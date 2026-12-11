[dora-analyse.md](https://github.com/user-attachments/files/36210953/dora-analyse.md)
# Analyse détaillée du DORA — DHCP en mode Simulation (Packet Tracer)

[[04 - DHCP-DNS|📘 Cours associé : DHCP/DNS]] · [[Cours/Exercices pratique réseau/dhcp/dhcp-exercice|Exercice DHCP et DHCP Relay]] · [[Idées-exercices-Cisco-Packet-Tracer]]

**Date :** 11/12/2026
**Contexte :** mode Simulation de Packet Tracer, filtre d'événements réglé sur `DHCP` uniquement. Nouveau PC (PC4) branché sur le switch côté réseau relayé (`192.168.10.32/27`), configuré en DHCP. Capture paquet par paquet (bouton Capture/Forward) des 4 échanges du DORA (Discover, Offer, Request, Ack), avec inspection du contenu de chaque paquet (PDU Information → onglet Outbound/Inbound PDU Details).

But : associer chaque paquet du DORA à sa signature dans l'inspecteur PT (champ `OP`, adresses IP source/destination, champs DHCP `CLIENT ADDRESS` / `YOUR CLIENT ADDRESS` / `SERVER ADDRESS`), pour reconnaître chaque étape sans ambiguïté.

## Rappel rapide du DORA

| # | Message | Émetteur | Mode | `OP` |
|---|---------|----------|------|------|
| 1 | Discover | Client | Broadcast | 1 (BOOTREQUEST) |
| 2 | Offer | Serveur | Unicast vers le relais | 2 (BOOTREPLY) |
| 3 | Request | Client | Broadcast | 1 (BOOTREQUEST) |
| 4 | Ack | Serveur | Unicast vers le relais | 2 (BOOTREPLY) |

Point important repéré pendant l'exercice : une fois le relais DHCP (`ip helper-address`) en jeu, **seuls les messages du client (Discover, Request) restent en broadcast** sur son propre réseau ; les réponses du serveur (Offer, Ack) repartent **en unicast directement vers l'adresse du routeur relais**, pas en broadcast généralisé.

## 1. DHCP Discover

![Paquet 1 - DHCP Discover](img/01-discover.png)

Le client ne connaît encore rien : adresse Ethernet de destination en broadcast (`FFFF.FFFF.FFFF`), `SRC IP` et `DST IP` à `0.0.0.0` / `255.255.255.255`, et tous les champs d'adresse DHCP (`CLIENT ADDRESS`, `YOUR CLIENT ADDRESS`, `SERVER ADDRESS`) encore à `0.0.0.0`. Le champ `OP` à `1` confirme qu'il s'agit d'un message émis par le client (BOOTREQUEST).

## 2. DHCP Offer

![Paquet 2 - DHCP Offer](img/02-offer.png)

Le serveur répond avec `OP:2` (BOOTREPLY). Il propose l'adresse via `YOUR CLIENT ADDRESS` et s'identifie via `SERVER ADDRESS`. Détail notable : la réponse part en **unicast** (`SRC IP` = adresse du serveur, `DST IP` = adresse du routeur relais), et non plus en broadcast — c'est le routeur qui se chargera de la retransmettre sur le bon segment. L'option DHCP 6 (serveur DNS) est également présente dans ce paquet.

## 3. DHCP Request

![Paquet 3 - DHCP Request](img/03-request.png)

Le client repasse en broadcast (`SRC IP:0.0.0.0`, `DST IP:255.255.255.255`), avec de nouveau `OP:1`. Il reprend cette fois les valeurs reçues dans l'Offer (`YOUR CLIENT ADDRESS` et `SERVER ADDRESS`) pour confirmer publiquement à tout le réseau quelle offre il accepte — utile si plusieurs serveurs DHCP avaient répondu, pour que les autres sachent qu'ils peuvent libérer leur proposition.

## 4. DHCP Ack

![Paquet 4 - DHCP Ack](img/04-ack.png)

Dernier message, `OP:2`, de nouveau en unicast vers le relais. `YOUR CLIENT ADDRESS` confirme définitivement la même adresse que dans l'Offer : ce n'est pas une nouvelle proposition, c'est la validation finale du bail.

## Ce qu'il faut retenir

- Le champ `OP` (1 = client, 2 = serveur) permet de savoir immédiatement qui a émis le paquet, sans avoir à se fier au nom de l'appareil affiché dans l'inspecteur.
- `SRC IP`/`DST IP` à `0.0.0.0`/`255.255.255.255` = broadcast du client (Discover, Request) ; une IP réelle des deux côtés = unicast serveur→relais (Offer, Ack).
- `YOUR CLIENT ADDRESS` qui passe de `0.0.0.0` à une vraie adresse marque le moment où une adresse est proposée (Offer), puis confirmée (Ack).
- Avec DHCP Relay, bien distinguer le trajet "broadcast local" (client ↔ switch local) du trajet "unicast routé" (serveur ↔ routeur relais) : les deux cohabitent dans le même échange DORA.

## Voir aussi

- [[Cours/Exercices pratique réseau/dhcp/dhcp-exercice|Exercice DHCP et DHCP Relay — Packet Tracer]] — l'exercice de configuration complet (topologie, problèmes rencontrés, solutions)
- [[04 - DHCP-DNS|Cours DHCP/DNS]] — chapitre 7 (fonctionnement du DORA)
- [[Idées-exercices-Cisco-Packet-Tracer]] — liste des exercices Packet Tracer
