# Plan 15 — Sécurité réseau

## But

Empêcher un client de dicter une cible, un impact ou un montant de dégâts.

## Travaux

1. Retirer le message actuel permettant d'endommager directement un `monsterId`.
2. Ne conserver que les intentions réellement nécessaires.
3. Valider structure, valeurs finies, séquences et fréquence des messages.
4. Déclencher les armes automatiques exclusivement dans la simulation serveur.
5. Vérifier joueur vivant, loadout valide et cooldown.
6. Refuser séquences anciennes, dupliquées ou trop éloignées.
7. Ajouter des limites d'entités et d'événements par joueur.
8. Tester falsification de cible, dégâts, position et cadence.

## Acceptation

Un client modifié ne peut obtenir aucun dégât supplémentaire en forgeant des messages.
