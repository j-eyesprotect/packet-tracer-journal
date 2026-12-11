# Exercice — Service DNS et résolution de noms (Cisco Packet Tracer)

[[04 - DHCP-DNS|📘 Cours associé : DHCP/DNS]] · [[Cours/Exercices pratique réseau/dhcp/dhcp-exercice|Exercice précédent : DHCP et DHCP Relay]] · [[Cours/Exercices pratique réseau/panne/panne-exercice|Exercice suivant : Panne DHCP]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

**Date :** 11/12/2026
**Contexte :** suite directe de l'exercice DHCP/DHCP Relay, sur la même topologie VLSM (`192.168.10.0/27` et `192.168.10.32/27`). Objectif (chapitres 2 et 3 du cours DNS) : ajouter un service DNS, créer un enregistrement manuellement, et vérifier la résolution depuis un client.

## Objectif

1. Activer un service DNS (intégré au serveur DHCP existant, `Server0`, plutôt qu'un serveur dédié).
2. Créer un enregistrement A manuellement.
3. Tester la résolution de noms depuis un client Packet Tracer.

## Déroulé et étapes

### 1. Activation du service DNS

Sur `Server0` → onglet **Services** → **DNS**, service basculé sur **On**.

![Étape 1 - activation du service DNS](img/01-dns-activation.png)

### 2. Création de l'enregistrement A

Dans la section "Resource Records" :
- **Name :** `www.tssr.local`
- **Type :** `A Record`
- **Address :** `192.168.10.30` (adresse de `Server0` lui-même, pour pouvoir tester simplement avec un ping)

Après **Add** puis **Save**, l'enregistrement apparaît dans le tableau.

![Étape 2 - enregistrement A créé](img/02-dns-arecord.png)

### 3. Test de résolution depuis un client

Sur PC4 (déjà configuré en DHCP, avec `192.168.10.30` reçu comme DNS Server), dans **Desktop → Command Prompt** :

```
ping www.tssr.local
```

![Étape 3 - test de résolution via ping](img/03-dns-ping-test.png)

**Résultat :**
```
Pinging 192.168.10.30 with 32 bytes of data:

Reply from 192.168.10.30: bytes=32 time<1ms TTL=127
Reply from 192.168.10.30: bytes=32 time<1ms TTL=127
Reply from 192.168.10.30: bytes=32 time<1ms TTL=127
Reply from 192.168.10.30: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.10.30:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

Le client a bien traduit `www.tssr.local` en `192.168.10.30` **avant** d'envoyer le premier paquet ICMP (visible sur la ligne "Pinging 192.168.10.30..." alors que la commande tapée visait le nom) : la résolution DNS fonctionne.

## Points à retenir

- Packet Tracer ne propose pas de commande `nslookup` sur ses PC : le test de résolution se fait indirectement, via `ping <nom>` (ou la Web Browser app) — si le ping aboutit sur la bonne IP, la résolution a eu lieu.
- Le service DNS peut être intégré au même serveur que le DHCP (plus simple en labo), ou être un serveur dédié — les deux sont valables.
- Pour que la résolution fonctionne côté client, celui-ci doit connaître l'adresse du serveur DNS : ici c'est le pool DHCP qui la lui transmet automatiquement (`DNS Server : 192.168.10.30`), pas besoin de la saisir à la main.

## Voir aussi

- [[04 - DHCP-DNS|Cours — DHCP/DNS]] (chapitres 2 et 3 : enregistrements DNS, résolution de noms)
- [[Cours/Exercices pratique réseau/dhcp/dhcp-exercice|Exercice DHCP et DHCP Relay]] — topologie et configuration DHCP réutilisées ici
- [[Cours/Exercices pratique réseau/dhcp/dora-analyse|Analyse détaillée du DORA]]
- [[Cours/Exercices pratique réseau/panne/panne-exercice|Exercice Panne DHCP]] — panne volontaire du service, sur la même topologie
- [[Idées-exercices-Cisco-Packet-Tracer]] — idées d'exercices dont celui-ci est issu
- [[Index - Réseau]] · [[Roadmap - Réseau]]
