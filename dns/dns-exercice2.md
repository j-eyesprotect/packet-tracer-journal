# Exercice — DNS pour désigner des postes par nom (suite)

[[04 - DHCP-DNS|📘 Cours associé : DHCP/DNS]] · [[Cours/Exercices pratique réseau/dns/dns-exercice|Exercice précédent : DNS (enregistrement de base)]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

**Date :** 11/12/2026
**Contexte :** complément direct de [[Cours/Exercices pratique réseau/dns/dns-exercice|l'exercice DNS précédent]]. Un seul enregistrement (`www.tssr.local` → le serveur lui-même) ne montrait pas vraiment l'intérêt du DNS. Idée : donner un nom à des postes réels du réseau (les PC "Commerciaux") et vérifier qu'on peut les joindre par leur nom depuis un autre sous-réseau, à travers le routeur.

## Rappel de topologie (issue de l'exercice VLSM)

D'après [[Cours/Exercices pratique réseau/vlsm/vlsm-exercice|l'exercice VLSM]] :
- **Commerciaux** → côté `Gig0/0` du routeur → `PC0` et `PC1` (et `Server0`), réseau `192.168.10.0/27`
- **Direction** → côté `Gig0/1` → `PC2`, `PC3`, `PC4`, `PC5`, réseau `192.168.10.32/27`

## Étapes

### 1. Relevé des IP actuelles

Les deux PC Commerciaux étant en DHCP, leurs adresses sont relevées via `ipconfig` :
- `PC0` → `192.168.10.2`
- `PC1` → `192.168.10.3`

### 2. Création des enregistrements A

Sur `Server0` → **Services → DNS**, deux nouveaux enregistrements ajoutés à la suite de `www.tssr.local` :
- `commercial1.local` → `192.168.10.2`
- `commercial2.local` → `192.168.10.3`

![Enregistrements DNS Commerciaux](img/01-dns-records-commerciaux.png)

### 3. Test depuis le réseau Direction

Depuis un PC du réseau Direction (côté `Gig0/1`), dans **Desktop → Command Prompt** :

```
C:\>ping commercial1.local

Pinging 192.168.10.2 with 32 bytes of data:

Request timed out.
Reply from 192.168.10.2: bytes=32 time<1ms TTL=127
Reply from 192.168.10.2: bytes=32 time=4ms TTL=127
Reply from 192.168.10.2: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.10.2:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),

C:\>ping commercial2.local

Pinging 192.168.10.3 with 32 bytes of data:

Request timed out.
Reply from 192.168.10.3: bytes=32 time=8ms TTL=127
Reply from 192.168.10.3: bytes=32 time=8ms TTL=127
Reply from 192.168.10.3: bytes=32 time=8ms TTL=127

Ping statistics for 192.168.10.3:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
```

**Résultat :** les deux noms sont résolus vers les bonnes adresses (`192.168.10.2` et `192.168.10.3`), et le ping aboutit (3 réponses sur 4) **en traversant le routeur**, puisque le PC qui teste est sur le réseau Direction et les cibles sur le réseau Commerciaux.

Le premier `Request timed out` sur chaque test n'est pas une erreur de configuration : c'est le même phénomène déjà rencontré et documenté dans [[Cours/Exercices pratique réseau/vlsm/vlsm-exercice|l'exercice VLSM]] — le tout premier paquet échoue le temps que la résolution ARP se fasse entre les deux sous-réseaux, puis tout passe normalement ensuite.

## Ce que ça démontre

- Un enregistrement A peut pointer vers n'importe quel hôte du réseau, pas seulement vers le serveur qui héberge le service DNS.
- La résolution de noms fonctionne de bout en bout **à travers un routeur**, entre deux sous-réseaux différents (Direction → Commerciaux), sans configuration DNS supplémentaire côté client — seul le DNS Server reçu par DHCP est nécessaire.
- Le DNS devient réellement utile dans un contexte d'administration réseau : on peut désigner des postes par leur rôle (`commercial1`, `commercial2`) plutôt que par une IP qu'il faudrait retenir ou re-belle à chaque changement de bail DHCP.

## Limite à garder en tête

Ces enregistrements pointent vers des adresses attribuées dynamiquement par DHCP. Si `PC0` ou `PC1` recevait un nouveau bail avec une IP différente (ex. après un `ipconfig /release` suivi d'un redémarrage du service DHCP), l'enregistrement DNS resterait figé sur l'ancienne adresse jusqu'à mise à jour manuelle — ici pas de DNS dynamique (DDNS). En entreprise réelle, ce cas est généralement traité soit avec des réservations DHCP (adresse fixe liée à l'adresse MAC), soit avec du DNS dynamique couplé au DHCP.

## Voir aussi

- [[Cours/Exercices pratique réseau/dns/dns-exercice|Exercice DNS (enregistrement de base)]]
- [[Cours/Exercices pratique réseau/vlsm/vlsm-exercice|Exercice VLSM]] — origine de la topologie Commerciaux/Direction et du phénomène ARP
- [[Cours/Exercices pratique réseau/dhcp/dhcp-exercice|Exercice DHCP et DHCP Relay]]
- [[04 - DHCP-DNS|Cours — DHCP/DNS]]
- [[Index - Réseau]] · [[Roadmap - Réseau]]
