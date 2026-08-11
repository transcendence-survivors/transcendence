# Plan 07 — Rendu sans lights ni ombres

## But

Supprimer toutes les lights Babylon.js, les shadow maps et les shadow casters. Toute la perception lumineuse doit provenir du post-process. La scène s'assombrit avec la distance monde au rayon de lumière.

## Architecture cible

Le terrain et les objets utilisent des matériaux non éclairés ou emissifs qui conservent leurs couleurs et textures. Un post-process reçoit la position monde du rayon, le rayon intérieur, le rayon extérieur, la couleur de lumière, le niveau de pénombre et le temps. La profondeur de scène permet de reconstruire la position monde de chaque pixel. La distance horizontale entre cette position et le rayon produit un facteur de luminosité continu.

## Travaux

1. Inventorier `HemisphericLight`, `PointLight`, `ShadowGenerator`, `addShadowCaster`, `receiveShadows` et les options de shadow map.
2. Créer un post-process de lighting radial ayant accès à la depth texture.
3. Reconstruire la position monde avec l'inverse de la matrice view-projection.
4. Calculer la distance sur le plan XZ au centre autoritaire `rayX/rayZ`.
5. Produire une zone intérieure lisible, une transition douce et une pénombre extérieure configurable.
6. Appliquer une correction colorimétrique chaude près du rayon et désaturée dans l'obscurité.
7. Préserver les effets emissifs de l'aura, du slash et de la boule de feu après l'assombrissement de base.
8. Supprimer la lumière hémisphérique de `GameScene`.
9. Supprimer la point light, le `ShadowGenerator` et toutes les inscriptions de shadow casters de `MapGenerator`.
10. Retirer les API de shadow casting de la carte, des joueurs et des monstres.
11. Convertir les matériaux dépendant des lights vers des matériaux non éclairés cohérents.
12. Vérifier relief, brouillard, frontière, monstres, joueurs, UI et transparences.
13. Mesurer le coût de la depth texture et du post-process sur les résolutions cibles.
14. Intégrer l'effet à la chaîne existante sans créer plusieurs depth renderers.
15. Ajouter des réglages de qualité pour la reconstruction et les effets secondaires, sans modifier la règle de luminosité.

## Bugs à surveiller

- Écart entre la position visuelle du rayon et les uniforms pendant interpolation.
- Halo attaché à la caméra au lieu du monde.
- Objets transparents non assombris ou assombris deux fois.
- Ciel et UI affectés par le post-process.
- Banding dans la transition sombre.
- Matériaux GLB noirs après retrait des lights.

## Performance

- Une seule depth texture partagée.
- Aucun cube shadow map 2048, aucun refresh de shadow map.
- Uniforms mis à jour seulement quand leur valeur change.
- Shader sans boucle dépendant du nombre d'objets.
- Variante de qualité basse sans bruit spatial supplémentaire.

## Acceptation

La scène ne contient aucune light ni shadow map. Deux objets à égale distance monde du rayon reçoivent la même luminosité indépendamment de la caméra. La transition est continue, le centre reste lisible et l'extérieur devient progressivement sombre.
