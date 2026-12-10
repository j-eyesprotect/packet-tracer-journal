# Commandes — Exercice DHCP / DHCP Relay

Commandes spécifiques à cet exercice. Pour les commandes CLI Cisco de base (modes, navigation, sauvegarde...), voir [`commande-base/cisco-ios-bases.md`](../commande-base/cisco-ios-bases.md).

## Côté routeur (CLI Cisco)

### Sauvegarder la configuration en NVRAM

```
copy running-config startup-config
```

### Configurer le relais DHCP (DHCP Relay) sur une interface

Depuis le mode privilégié :

```
configure terminal
interface gigabitEthernet 0/1
 ip helper-address 192.168.10.30
end
```

- `ip helper-address <ip>` : sur l'interface qui fait face au réseau sans serveur DHCP local, transforme les broadcasts DHCP reçus sur cette interface en requêtes unicast vers l'adresse IP indiquée (le serveur DHCP). S'applique en mode configuration d'interface (`Router(config-if)#`).

### Vérifier qu'un helper-address est bien configuré

```
show ip interface gigabitEthernet 0/1
```

Repérer la ligne `Helper address is <ip>` (au lieu de `Helper address is not set`).

## Côté PC (invite de commandes Packet Tracer)

### Voir la configuration IP complète (IP, masque, gateway, DNS, serveur DHCP)

```
ipconfig /all
```

### Libérer le bail DHCP actuel

```
ipconfig /release
```

### Redemander un nouveau bail DHCP

```
ipconfig /renew
```

Combo `/release` + `/renew` : plus fiable et plus rapide que de rebasculer l'onglet Desktop entre "Static" et "DHCP" pour forcer une nouvelle demande DHCP.

**Note :** `ipconfig /flushdns` n'existe pas sur l'OS simplifié des PC Packet Tracer (commande invalide).

## Côté serveur DHCP (Server0 → Services → DHCP)

Pas de commande CLI ici (configuration par formulaire graphique), mais paramètres clés d'un pool :

| Champ | Rôle |
|---|---|
| Pool Name | Nom du pool (ex: `serverPool`, `LAN2`) |
| Default Gateway | Passerelle distribuée aux clients de ce pool |
| DNS Server | Serveur DNS distribué aux clients |
| Start IP Address | Première adresse distribuable du pool |
| Subnet Mask | Masque du réseau couvert par ce pool |

**Règle importante retenue de cet exercice** : un pool ne couvre qu'un seul réseau/sous-réseau. Pour distribuer des adresses sur plusieurs réseaux routés (même via DHCP relay), il faut un pool distinct par réseau, avec sa propre plage d'adresses et sa propre passerelle.
