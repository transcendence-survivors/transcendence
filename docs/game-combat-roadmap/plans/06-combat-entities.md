# Plan 06 — Entités de combat

## But

Simuler les projectiles et zones persistantes côté serveur.

## Travaux

1. Créer `CombatEntitySystem` et une classe abstraite de comportement runtime.
2. Ajouter les comportements projectile, zone persistante et attaque temporaire.
3. Mettre à jour position, terrain, phase et expiration à chaque tick.
4. Détecter les collisions sans Babylon.js.
5. Mémoriser les cibles déjà touchées et les cooldowns de contact.
6. Gérer pénétration, disparition de cible et départ du propriétaire.
7. Plafonner les entités actives par joueur et par room.
8. Diffuser seulement les champs nécessaires à l'interpolation.
9. Supprimer les entités de manière déterministe.

## Acceptation

Les trajectoires sont déterministes, une arrivée tardive reçoit les entités actives et aucune entité ne survit à sa condition de fin.
