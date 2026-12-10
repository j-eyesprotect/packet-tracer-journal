# Commandes — Exercice VLSM

Commandes spécifiques à cet exercice. Pour les bases Cisco IOS (modes, navigation générale), voir `commande-base/cisco-ios-bases.md`.

## Configuration du routeur

```
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.224
no shutdown

interface gigabitEthernet 0/1
ip address 192.168.10.33 255.255.255.248
no shutdown
```

## Vérification des interfaces

```
do show ip interface brief
```

Affiche, pour chaque interface : adresse IP, méthode (manuelle/DHCP), état administratif et état du protocole. Commande utilisée ici pour diagnostiquer une interface mal configurée (voir `exercice.md`, problème n°1).

## Configuration des PC (via l'interface graphique, pas en CLI)

Desktop → IP Configuration → Static :

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.10.2 | 255.255.255.224 | 192.168.10.1 |
| PC2 | 192.168.10.3 | 255.255.255.224 | 192.168.10.1 |
| PC3 | 192.168.10.34 | 255.255.255.248 | 192.168.10.33 |
| PC4 | 192.168.10.35 | 255.255.255.248 | 192.168.10.33 |

## Tests de connectivité (Desktop → Command Prompt, sur un PC)

```
ping 192.168.10.3    (PC1 → PC2, intra-sous-réseau)
ping 192.168.10.34   (PC1 → PC3, inter-sous-réseaux, via le routeur)
```
