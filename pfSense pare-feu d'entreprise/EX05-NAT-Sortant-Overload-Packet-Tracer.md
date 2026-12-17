# Exercice 5 — NAT sortant manuel (overload) (Cisco Packet Tracer)

**Date :** 17/12/2026
**Statut : ⏹️ abandonné, remplacé par [[EX06-Pare-feu-NAT-ASA-Packet-Tracer|Exercice 6]].**
**Contexte :** suite de [[EX04-ACL-Ordre-Evaluation-Packet-Tracer|Exercice 4]]. On quitte l'ASA pour revenir sur un routeur Cisco classique, cette fois pour pratiquer le NAT sortant configuré "à la main" — à comparer avec l'automatisme du NAT sortant de pfSense vu au chapitre 5 du cours.

**Pourquoi abandonné :** configuré trop vite, sans vérifier que toutes les interfaces concernées (notamment la sortie de `Router4` vers `Cloud0`) avaient bien une IP — confusion et perte de temps en conséquence. Plutôt que de corriger ce montage ponctuellement, décision de tout reconstruire proprement depuis zéro (nouveaux appareils) avec une méthodologie structurée, documentée dans `Cours/méthodologie Claude/`. Voir [[EX06-Pare-feu-NAT-ASA-Packet-Tracer|Exercice 6]] pour la suite.

[[05 - Pare-feux d'entreprise|📘 Cours associé : Pare-feux d'entreprise]] · [[Idées-exercices-Cisco-Packet-Tracer]] · [[EX04-ACL-Ordre-Evaluation-Packet-Tracer|Exercice 4]] · [[Index - Réseau]] · [[Roadmap - Réseau]]

## Objectif

Sur un routeur Cisco classique, désigner une interface inside/outside, écrire l'access-list qui définit le trafic à traduire, puis activer le NAT dynamique avec l'option `overload` (PAT) — et comparer cette démarche manuelle à l'automatisme du NAT sortant de pfSense.

## Déroulé et étapes

*(à compléter au fur et à mesure)*

## Suite (à faire)

- À définir une fois l'exercice commencé.

## Voir aussi

- [[EX04-ACL-Ordre-Evaluation-Packet-Tracer|Exercice 4 — ordre d'évaluation des ACL]]
- [[05 - Pare-feux d'entreprise|Cours — Pare-feux d'entreprise]]
- [[Idées-exercices-Cisco-Packet-Tracer]]
- [[Index - Réseau]] · [[Roadmap - Réseau]]
