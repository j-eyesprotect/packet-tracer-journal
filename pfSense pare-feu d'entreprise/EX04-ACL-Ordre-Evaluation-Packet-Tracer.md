# Exercice 4 — Ordre d'évaluation des ACL (Cisco Packet Tracer)

**Date :** 17/12/2026
**Statut : ✅ terminé.**
**Contexte :** suite logique de [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3]]. Changement de sujet : plus la logique inside/outside de l'ASA, mais le piège classique d'une ACL Cisco IOS mal ordonnée — une règle large placée avant une règle précise rend cette dernière inutile, quel que soit l'équipement (ASA ou routeur classique).

[[05 - Pare-feux d'entreprise|📘 Cours associé : Pare-feux d'entreprise]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

## Objectif

Construire une ACL étendue à plusieurs lignes sur un routeur Cisco classique (hors ASA), en plaçant volontairement une règle large avant une règle précise, et constater que la règle précise ne s'applique jamais — démonstration concrète du piège d'ordre d'évaluation (chapitre 3 du cours).

## Choix du support

Appliqué sur `Router4` plutôt que sur l'ASA ou sur `Router0` :
- `Router0` reste "propre" (inchangé depuis l'exercice 3).
- Le but est de montrer que ce piège n'est pas spécifique à l'ASA — c'est une mécanique générale des ACL Cisco, qu'on retrouve sur n'importe quel routeur IOS.

## Configuration

Sur `Router4`, interface `GigabitEthernet0/1` (face à l'ASA — donc côté "intérieur" pour ce routeur) :

```
Router4(config)# access-list 101 permit icmp any any
Router4(config)# access-list 101 deny icmp host 192.168.10.2 any
Router4(config)# interface GigabitEthernet0/1
Router4(config-if)# ip access-group 101 in
```

- Ligne 1 (large) : autorise tout l'ICMP entrant sur l'interface.
- Ligne 2 (précise) : censée bloquer spécifiquement l'hôte `192.168.10.2` (PC0) — mais ne sera jamais évaluée, l'ACL s'arrêtant à la première ligne qui correspond.

## Test

Ping depuis PC0 (`192.168.10.2`) vers `203.0.113.2` (au-delà de `Router4`) :

```
Pinging 203.0.113.2 with 32 bytes of data:
Request timed out.
Request timed out.
Request timed out.
Reply from 203.0.113.2: bytes=32 time=8ms TTL=253

Ping statistics for 203.0.113.2:
    Packets: Sent = 4, Received = 1, Lost = 3 (75% loss)
```

✅ **Le dernier ping passe**, malgré le `deny host 192.168.10.2 any` configuré en ligne 2 — preuve que la règle précise n'a jamais été appliquée, capturée en amont par la règle large.

Les 3 premiers timeouts ne sont pas liés à l'ACL : c'est le même phénomène de délai de résolution ARP déjà observé plusieurs fois dans [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3]] — le chemin traverse plusieurs sauts (`PC0 → Switch0 → Router0 → ASA0 → Router4`), et chaque segment doit résoudre son ARP avant que le paquet circule bout en bout dans la fenêtre de timeout.

## Conclusion

Confirmation pratique du principe du cours (chapitre 3) : dans une ACL, **l'ordre des règles prime sur leur précision**. Une règle large positionnée avant une règle précise rend cette dernière totalement inopérante, quel que soit l'équipement (ASA ou routeur IOS classique). D'où l'importance de toujours placer les règles les plus spécifiques en premier.

## Suite (à faire)

- Inverser l'ordre des deux lignes (deny précis en premier, permit large ensuite) et confirmer que PC0 est alors effectivement bloqué, pour boucler la démonstration dans les deux sens.
- Suite de la série : [[EX05-NAT-Sortant-Overload-Packet-Tracer|Exercice 5 — NAT sortant manuel (overload)]].

## Voir aussi

- [[EX03-Pare-feu-entreprise-ASA-ACL-Packet-Tracer|Exercice 3 — architecture ASA finale, deny-all confirmé]]
- [[EX05-NAT-Sortant-Overload-Packet-Tracer|Exercice 5 — NAT sortant manuel (overload)]]
- [[05 - Pare-feux d'entreprise|Cours — Pare-feux d'entreprise]]
- [[Idées-exercices-Cisco-Packet-Tracer]]
- [[Index - Réseau]] · [[Roadmap - Réseau]]
