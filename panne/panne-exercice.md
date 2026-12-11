# Exercice — Panne volontaire du service DHCP (Cisco Packet Tracer)

[[04 - DHCP-DNS|📘 Cours associé : DHCP/DNS]] · [[Cours/Exercices pratique réseau/dns/dns-exercice|Exercice précédent : DNS]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

**Date :** 11/12/2026
**Contexte :** dernier des 3 exercices DHCP/DNS de la série, sur la même topologie VLSM. Objectif : couper volontairement le service DHCP et observer concrètement ce que vit un client qui ne reçoit aucune réponse — pour relier ça à un cas réel de panne de service.

## Objectif

1. Désactiver le service DHCP sur `Server0`.
2. Brancher un nouveau client n'ayant jamais obtenu de bail.
3. Observer en mode Simulation ce qui se passe (ou plutôt, ce qui ne se passe pas).
4. Vérifier côté client le résultat final (`ipconfig /all`).

## Déroulé et étapes

### 1. Coupure du service

Sur `Server0` → **Services → DHCP** → service basculé sur **Off**.

### 2. Nouveau client (PC5)

Un nouveau PC (`PC5`) branché sur le switch du côté serveur (Switch1), jamais configuré auparavant, basculé en **DHCP** dans sa configuration IP — donc sans aucun bail en cache, pour un test propre.

### 3. Observation en mode Simulation

Filtre toujours réglé sur `DHCP`. Le Discover de PC5 est capturé pas à pas, comme pour l'exercice du DORA.

![Panne - simulation du Discover sans réponse](img/01-panne-simulation.png)

**Constat :** le Discover suit exactement le même chemin que lors d'un DHCP fonctionnel (PC5 → Switch1 → Router0 → Switch0 → inondation vers `Server0`, `PC0`, `PC1`), mais s'arrête net une fois arrivé sur le segment du serveur. L'icône barrée (croix rouge) sur `Server0` indique que le paquet a été reçu puis **ignoré** : il n'y a plus de service pour le traiter. **Aucun Offer ne repart.**

PC5 a renvoyé plusieurs Discover successifs sans qu'aucune réponse n'arrive (comportement normal d'un client DHCP réel : il retente plusieurs fois avant d'abandonner).

### 4. Vérification côté client

Repassage en mode Realtime, puis sur PC5 → **Desktop → Command Prompt** :

```
ipconfig /all
```

![Panne - ipconfig /all sur PC5](img/02-panne-ipconfig.png)

**Résultat :**
```
IPv4 Address....................: 0.0.0.0
Subnet Mask.....................: 0.0.0.0
Default Gateway.................: ::
                                   0.0.0.0
DHCP Servers....................: 0.0.0.0
DNS Servers.....................: ::
                                   0.0.0.0
```

Tout est resté à `0.0.0.0` : aucune adresse, aucune passerelle, aucun serveur DNS — rien n'a jamais été attribué.

## Point à retenir — comparaison avec un vrai poste Windows

Sur un vrai PC Windows, en l'absence de réponse DHCP, le système s'auto-attribue généralement une adresse **APIPA** (`169.254.x.x`), pour permettre au moins une communication locale sur le même segment. **Packet Tracer ne simule pas ce mécanisme** : son modèle simplifié reste purement à `0.0.0.0`, sans aucune auto-attribution. À garder en tête si on compare ce labo à un cas réel en entreprise.

## Lien avec un cas réel

Une panne de service DHCP en entreprise a exactement ce symptôme pour l'utilisateur : "je n'ai plus de réseau", alors que le câblage, le switch et le routeur fonctionnent très bien. Le réflexe de diagnostic est le même qu'ici :
1. Vérifier côté client (`ipconfig /all`) si une adresse a été reçue.
2. Si tout est à 0.0.0.0 (ou en APIPA sur un vrai poste), suspecter le service DHCP plutôt que la couche physique/switching.
3. Vérifier l'état du service côté serveur (ou du relais, si le client est sur un réseau distant).

## Voir aussi

- [[04 - DHCP-DNS|Cours — DHCP/DNS]]
- [[Cours/Exercices pratique réseau/dhcp/dhcp-exercice|Exercice DHCP et DHCP Relay]]
- [[Cours/Exercices pratique réseau/dhcp/dora-analyse|Analyse détaillée du DORA]]
- [[Cours/Exercices pratique réseau/dns/dns-exercice|Exercice DNS]]
- [[Idées-exercices-Cisco-Packet-Tracer]] — idées d'exercices dont celui-ci est issu
- [[Index - Réseau]] · [[Roadmap - Réseau]]
