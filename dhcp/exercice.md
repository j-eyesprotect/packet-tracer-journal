# Exercice — DHCP et DHCP Relay (Cisco Packet Tracer)

**Date :** 10/12/2026
**Contexte :** suite directe du cours DHCP/DNS. Reprise d'une sauvegarde de l'exercice VLSM déjà réalisé, pour ne pas repartir de zéro.

## Topologie

- Routeur central avec deux interfaces :
  - `GigabitEthernet0/0` — `192.168.10.1/27` → réseau 1 (`192.168.10.0/27`, plage utile `.1` à `.30`)
  - `GigabitEthernet0/1` — `192.168.10.33/27` → réseau 2 (`192.168.10.32/27`, plage utile `.33` à `.62`)
- Réseau 1 : switch + PC0, PC1, et un serveur (`Server0`)
- Réseau 2 : switch + PC2, PC3

## Objectif

1. Faire fonctionner le DHCP sur le réseau 1 via `Server0`.
2. Étendre ce même service DHCP au réseau 2, sans y ajouter de deuxième serveur, grâce au DHCP relay (`ip helper-address`).

## Déroulé et étapes

### 1. Adresse IP fixe du serveur DHCP

`Server0` configuré en IP statique sur le réseau 1 :
- IP : `192.168.10.30`
- Masque : `255.255.255.224` (/27)
- Passerelle : `192.168.10.1`

Point d'attention : la topologie reprise était en VLSM (masques en /27), pas en /24 comme un ancien labo. Il a fallu recalculer la plage valide (`.1` à `.30` pour le réseau 1) avant de choisir l'IP du serveur.

### 2. Premier pool DHCP (réseau 1)

Dans **Server0 → Services → DHCP**, service activé, premier pool créé :
- Pool Name : `LAN1` (renommé par la suite en `serverPool`, voir "Problème rencontré" plus bas)
- Default Gateway : `192.168.10.1`
- DNS Server : `192.168.10.30`
- Start IP Address : `192.168.10.2`
- Subnet Mask : `255.255.255.224`

PC0 et PC1 basculés en DHCP (Desktop → IP Configuration → DHCP) : IP bien reçue.

### 3. Sauvegarde de la configuration du routeur

Oubli initial : toute la configuration IP du routeur n'était pas sauvegardée en NVRAM. Corrigé avec :

```
copy running-config startup-config
```

### 4. Problème rencontré — Gateway et DNS non distribués

**Symptôme :** les PC recevaient bien une IP et un masque corrects via DHCP, mais `ipconfig /all` affichait `Default Gateway: 0.0.0.0` et `DNS Servers: 0.0.0.0`, alors que le pool `LAN1` affichait pourtant les bonnes valeurs dans le tableau du serveur.

**Diagnostic effectué :**
- Vérification manuelle des champs du pool (Default Gateway / DNS Server) → corrects, aucune erreur de saisie.
- Tentative de redémarrage du service DHCP (Off puis On) → sans effet.
- Tentative de renouvellement de bail côté PC (bascule Static/DHCP, puis `ipconfig /release` + `ipconfig /renew`) → sans effet, le problème venait du serveur, pas du client.

**Solution qui a fonctionné :** suppression complète du pool `LAN1` et recréation d'un pool neuf (nommé `serverPool`, en reprenant le pool par défaut généré par Packet Tracer plutôt qu'un pool custom) avec exactement les mêmes valeurs. Après cette recréation, gateway et DNS sont bien distribués.

**Hypothèse retenue :** bug/état interne buggé du service DHCP de Packet Tracer sur un pool édité plusieurs fois, non résolu par un simple redémarrage du service — seule la suppression/recréation du pool a permis de repartir d'un état propre.

**Vérification finale (PC1, via `ipconfig /release` puis `/renew`) :**
```
IP Address......................: 192.168.10.3
Subnet Mask.....................: 255.255.255.224
Default Gateway.................: 192.168.10.1
DNS Server.....................: 192.168.10.30
```

### 5. DHCP Relay pour le réseau 2

Le réseau 2 (PC2, PC3) n'a pas de serveur DHCP local. Plutôt que d'en installer un deuxième, configuration d'un relais DHCP sur l'interface du routeur qui fait face à ce réseau :

```
configure terminal
interface gigabitEthernet 0/1
 ip helper-address 192.168.10.30
end
```

Vérification : `show ip interface gigabitEthernet 0/1` → ligne `Helper address is 192.168.10.30` (au lieu de "not set").

### 6. Problème rencontré — Aucune IP disponible pour le réseau 2

**Symptôme :** après configuration du relais, PC2 ne recevait toujours pas d'adresse en DHCP.

**Diagnostic (trouvé par Fatal_Rat) :** le relais transporte bien la requête jusqu'au serveur, mais le serveur n'avait qu'un seul pool (`serverPool`), couvrant uniquement `192.168.10.0/27`. Il n'avait donc aucune adresse à distribuer pour le réseau `192.168.10.32/27`.

**Solution :** ajout d'un second pool sur le serveur, dédié au réseau 2 :
- Pool Name : `LAN2`
- Default Gateway : `192.168.10.33`
- DNS Server : `192.168.10.30`
- Start IP Address : `192.168.10.34`
- Subnet Mask : `255.255.255.224`

**Résultat (PC2) :**
```
IPv4 Address....................: 192.168.10.34
Subnet Mask.....................: 255.255.255.224
Default Gateway.................: 192.168.10.33
DHCP Servers....................: 192.168.10.30
DNS Servers.....................: 192.168.10.30
```

## Conclusion

- Un serveur DHCP ne peut distribuer que des adresses appartenant à un pool qu'il connaît explicitement : un réseau routé supplémentaire nécessite son propre pool, même si le relais fonctionne.
- Le DHCP relay (`ip helper-address`) ne fait que transporter la requête ; il ne crée pas d'adresses disponibles côté serveur.
- Toujours vérifier côté client (`ipconfig /all`) plutôt que de se fier uniquement à l'affichage GUI de Packet Tracer, qui peut être trompeur ou refléter un état buggé côté serveur.

## Commandes utilisées

Voir [`commandes.md`](./commandes.md) dans ce même dossier pour la liste complète des commandes CLI utilisées dans cet exercice (en plus des commandes de base déjà présentes dans [`commande-base/`](../commande-base/)).
