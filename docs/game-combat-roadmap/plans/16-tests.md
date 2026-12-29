# Plan 16 — Tests

## But

Garantir le combat indépendamment du rendu et des conditions réseau.

## Travaux

1. Tester cercle, secteur, segment et rotation.
2. Tester les cooldowns avec horloge contrôlée.
3. Tester chaque cycle d'arme et chaque transition de phase.
4. Tester plusieurs joueurs frappant le même monstre au même tick.
5. Tester kill credit, XP, level-up, lifesteal et suppression unique.
6. Tester disparition du propriétaire ou de la cible.
7. Tester grands `dt` et rattrapage plafonné.
8. Tester sérialisation et arrivée tardive.
9. Tester le nettoyage des vues pendant les chargements asynchrones.
10. Tester les uniforms et calculs purs du lighting radial lorsque possible.
11. Ajouter une recette automatisée à quatre clients.

## Acceptation

Les tests sont déterministes, les trois sous-dépôts passent le typecheck et les scénarios critiques multijoueurs sont couverts.

## Livraison

Terminée. Les suites couvrent les géométries, cooldowns, cycles d'armes, impacts simultanés, récompenses, grands pas de simulation, quatre joueurs, sérialisation d'une arrivée tardive, nettoyage pendant les chargements asynchrones et calcul radial pur. Le test de sérialisation a également corrigé l'instanciation de `Life` par le décodeur Colyseus.
