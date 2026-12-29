# Plan 13 — Pipeline des assets

## But

Intégrer proprement les cinq GLB présents à la racine du dépôt parent.

## Travaux

1. Copier les GLB vers un dossier d'assets d'armes avec noms normalisés.
2. Conserver les informations d'attribution Quaternius.
3. Mesurer dimensions, origine, axes et hiérarchie de chaque modèle.
4. Définir dans un registre client scale, rotation, offset et point d'attache.
5. Vérifier les matériaux après suppression des lights.
6. Charger chaque fichier dans un `AssetContainer` unique.
7. Instancier les modèles sans recharger le réseau ni dupliquer les matériaux.
8. Prévoir un fallback visuel en cas d'échec de chargement.
9. Vérifier la libération à la fermeture de scène.

## Acceptation

Les assets sont correctement orientés sur tous les joueurs et un modèle donné n'est chargé qu'une fois par scène.

## Implémentation

- Les cinq sources Quaternius sont intégrées sous des noms normalisés dans `src/assets/models/weapons/quaternius`.
- `weaponModels` centralise attribution, dimensions, origine, axe longitudinal et transformations de rendu.
- Une bibliothèque partagée par scène charge chaque URL dans un unique `AssetContainer` puis instancie ses modèles.
- Les matériaux GLB passent par le pipeline unlit du monde et un volume magenta non éclairé sert de fallback.
- La fermeture de la scène invalide les chargements, détruit les instances et libère les containers.

La recette visuelle en jeu reste nécessaire pour valider finement les offsets sur les quatre avatars.
