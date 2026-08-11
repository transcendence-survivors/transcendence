# Plan 09 — Hache

## But

Lancer une hache devant le joueur puis la faire tournoyer à son point d'arrivée.

## Travaux

1. Créer `AxeWeapon extends ProjectileWeapon`.
2. Initialiser origine et direction depuis l'état serveur du joueur.
3. Simuler la phase `flying` jusqu'à la distance configurée.
4. Recaler la hauteur avec le terrain et passer en phase `spinning`.
5. Immobiliser le centre pendant la rotation.
6. Appliquer des dégâts périodiques dans un rayon avec cooldown par cible.
7. Synchroniser phase, position, temps de départ et expiration.
8. Faire tourner le GLB à partir du temps synchronisé, sans envoyer sa rotation à chaque frame.
9. Nettoyer l'entité à expiration ou fermeture de room.
10. Tester grands `dt`, relief, multi-hits et arrivée tardive.

## Acceptation

La position des dégâts correspond à la position affichée et la fréquence des contacts ne dépend pas du framerate client.
