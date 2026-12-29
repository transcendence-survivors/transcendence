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

## Budgets de régression

| Mesure | Budget |
|---|---:|
| Tick combat moyen à charge maximale | moins de 20 ms |
| Patch Colyseus maximal | moins de 256 Kio |
| Entités de combat par room | 128 maximum |
| FPS cible | 30 minimum |
| Temps de frame | 34 ms maximum |
| Draw calls | 450 maximum |
| Meshes | 700 maximum |
| Matériaux | 120 maximum |

## Livraison automatisée

La recette serveur simule 120 ticks avec quatre joueurs, les cinq armes au niveau maximal et 60 monstres. Elle mesure le temps moyen des ticks et la taille maximale des patches tout en vérifiant les plafonds d'entités. Le debug UI affiche FPS, temps de frame, draw calls, meshes et matériaux. Les seuils de rendu sont testés séparément et l'interpolation couvre les frames retardées ainsi que les grandes corrections de position.

## Recette matérielle restante

- Exécuter la scène en 1280×720, 1920×1080 et 2560×1440.
- Tester au moins un GPU intégré et un GPU dédié.
- Relever FPS, temps GPU, draw calls, meshes et matériaux après cinq minutes à charge maximale.
- Vérifier visuellement jitter, reconnexion, arrivée tardive, ghosts et effets persistants.
- Confirmer qu'une seule depth texture est utilisée par la chaîne de post-process.
