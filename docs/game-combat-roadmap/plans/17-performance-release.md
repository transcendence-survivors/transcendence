# Plan 17 — Performance et recette

## But

Valider la charge maximale réelle avant fusion.

## Travaux

1. Tester quatre joueurs avec toutes les armes et la population maximale de monstres.
2. Mesurer temps de tick serveur, nombre d'entités et taille des patches Colyseus.
3. Mesurer FPS, temps GPU, draw calls, meshes, matériaux et allocations.
4. Comparer le rendu avant et après suppression des shadow maps.
5. Vérifier que le post-process partage une seule depth texture.
6. Tester latence, jitter, reconnexion et arrivée tardive.
7. Vérifier absence de ghosts, clignotements, téléportations et effets persistants.
8. Ajuster interpolation et fréquence réseau sans déplacer l'autorité.
9. Tester plusieurs résolutions et profils GPU.
10. Documenter budgets et seuils de régression.

## Acceptation

La room reste stable à charge maximale, les ressources se libèrent à la sortie et le rendu respecte les budgets retenus sur les machines cibles.
