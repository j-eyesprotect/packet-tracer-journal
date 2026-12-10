# Commandes de base — Cisco IOS (routeur)

Fiche de référence pour démarrer sur un routeur Cisco (Packet Tracer ou matériel réel). Ces commandes sont la base indispensable avant d'aborder DHCP, VLAN, ACL ou NAT.

## 1. Les modes de la CLI Cisco

La CLI Cisco fonctionne par niveaux imbriqués. On ne peut configurer une interface que depuis le bon niveau.

| Mode | Invite affichée | Pour y entrer | Ce qu'on y fait |
|---|---|---|---|
| Mode utilisateur (User EXEC) | `Router>` | Connexion initiale | Consultation limitée, pas de modification possible |
| Mode privilégié (Privileged EXEC) | `Router#` | `enable` (depuis le mode utilisateur) | Consultation complète (`show ...`), sauvegarde, redémarrage |
| Mode configuration globale (Global Config) | `Router(config)#` | `configure terminal` (depuis le mode privilégié) | Paramètres globaux du routeur (hostname, routes statiques...) |
| Mode configuration d'interface | `Router(config-if)#` | `interface <type> <numéro>` (depuis le mode config globale) | Paramètres propres à une interface (IP, activation...) |

## 2. Se déplacer entre les modes

| Commande | Effet |
|---|---|
| `enable` (ou `en`) | Passe du mode utilisateur au mode privilégié |
| `disable` | Revient du mode privilégié au mode utilisateur |
| `configure terminal` (ou `conf t`) | Passe du mode privilégié au mode configuration globale |
| `exit` | Remonte d'un seul niveau (ex : interface → config globale) |
| `end` (ou `Ctrl+Z`) | Revient directement au mode privilégié depuis n'importe quel sous-mode |
| `?` | Affiche les commandes disponibles dans le mode actuel (aide contextuelle) |

## 3. Identifier et configurer une interface

Depuis le mode configuration globale (`Router(config)#`) :

```
interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.224
 no shutdown
```

- `interface <type> <numéro>` : entre dans la configuration de cette interface précise.
- `ip address <adresse> <masque>` : attribue l'adresse IPv4 et le masque de sous-réseau à l'interface.
- `no shutdown` : active l'interface (par défaut, toutes les interfaces d'un routeur sont désactivées/`administratively down`).
- `shutdown` : désactive l'interface (utile pour couper volontairement un lien, par exemple en TP de diagnostic de panne).

## 4. Vérifier l'état du routeur

Toutes ces commandes se tapent en mode privilégié (`Router#`).

| Commande | Utilité |
|---|---|
| `show ip interface brief` (ou `sh ip int br`) | Vue rapide : chaque interface, son IP, son statut up/down |
| `show ip interface <type> <numéro>` | Détail complet d'une interface précise (IP, masque, helper-address, ACL appliquée...) |
| `show ip route` | Affiche la table de routage du routeur |
| `show running-config` (ou `sh run`) | Affiche la configuration actuellement active en mémoire (RAM) |
| `show startup-config` (ou `sh start`) | Affiche la configuration qui sera chargée au prochain démarrage (NVRAM) |

## 5. Sauvegarder la configuration

Par défaut, toute configuration faite sur un routeur Cisco est stockée en RAM (`running-config`) et **disparaît au redémarrage**. Il faut explicitement la copier dans la mémoire NVRAM (`startup-config`) pour qu'elle survive à un reboot.

```
copy running-config startup-config
```

(abrégé : `copy run start`). Une confirmation de nom de fichier est demandée : valider avec Entrée pour garder le nom par défaut.

## 6. Autres commandes utiles de base

| Commande | Mode | Effet |
|---|---|---|
| `hostname <nom>` | Config globale | Change le nom du routeur affiché dans l'invite |
| `no ip domain-lookup` | Config globale | Désactive la résolution DNS automatique des commandes mal tapées (évite les longues pauses d'attente) |
| `do <commande>` | N'importe quel sous-mode config | Exécute une commande de mode privilégié (ex : `do show ip int br`) sans quitter le mode config |
| `write erase` | Mode privilégié | Efface la configuration de démarrage (NVRAM) — à utiliser avec précaution |
| `reload` | Mode privilégié | Redémarre le routeur |

## Notes
- Document évolutif : complété au fil des exercices Packet Tracer de ce dépôt.
- Les commandes spécifiques à un protocole (DHCP, VLAN, ACL, NAT...) sont documentées dans leur propre fiche `commandes.md`, dans le dossier de l'exercice correspondant.
