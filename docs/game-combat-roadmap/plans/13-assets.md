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
