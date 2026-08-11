# Plan 11 — Arc

## But

Créer une salve de trois flèches devant le joueur.

## Travaux

1. Créer `BowWeapon extends ProjectileWeapon`.
2. Générer une séquence de salve commune aux trois projectiles.
3. Calculer les directions gauche, centre et droite depuis l'orientation serveur.
4. Simuler vitesse, durée, terrain et collisions séparément.
5. Définir la pénétration initiale à une cible par flèche.
6. Empêcher une flèche de toucher deux fois la même cible.
7. Attacher le GLB de l'arc au joueur.
8. Instancier et orienter les flèches depuis un cache commun.
9. Interpoler leurs positions sans modifier leur logique de collision.
10. Tester angles, salves concurrentes et suppression à l'impact.

## Acceptation

Chaque tir crée exactement trois trajectoires, le spread est stable et les impacts restent autoritaires.
