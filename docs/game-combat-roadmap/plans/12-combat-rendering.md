# Plan 12 — Rendu générique des combats

## But

Afficher toutes les entités de combat avec un cycle de vie uniforme et optimisé.

## Architecture

- `CombatRenderer` écoute l'état et les événements.
- `CombatEntityView` définit création, synchronisation, mise à jour et destruction.
- `ProjectileView` factorise interpolation et orientation.
- `CombatViewFactory` associe le type réseau à sa vue.
- `CombatAssetLibrary` charge et met en cache les ressources.

## Travaux

1. Gérer ajout, changement et suppression Colyseus.
2. Traiter la suppression pendant un chargement asynchrone pour éviter les meshes fantômes.
3. Interpoler les états distants et snapper au-delà d'un seuil.
4. Dériver rotation et animations localement lorsque possible.
5. Créer des pools pour projectiles, impacts et slashs.
6. Partager matériaux, géométries et `AssetContainer`.
7. Éviter toute allocation Babylon.js dans la boucle par frame.
8. Disposer observers, pools, shaders et conteneurs à la fermeture.
9. Rendre local et distant avec le même pipeline.

## Acceptation

Une entité ajoutée puis retirée rapidement ne laisse aucun objet visible; le nombre de ressources GPU reste stable lors de tirs répétés.

## Implémentation

- `CombatRenderer` possède l'unique abonnement à `combatEntities` et le seul observer de frame du pipeline.
- `CombatEntityView` applique l'interpolation et le snap; `ProjectileView` dérive l'inclinaison depuis la direction synchronisée.
- `CombatViewFactory` associe les quatre types d'entités à leurs vues spécialisées et partage les sources procédurales du slash et de la boule de feu.
- `CombatAssetLibrary` charge les conteneurs de la hache et de la flèche une seule fois puis instancie leurs modèles.
- Un compteur de génération invalide toute création asynchrone retirée, remplacée ou disposée avant la fin du chargement.
- `WeaponAttachmentRenderer` met en cache séparément les modèles persistants attachés aux joueurs locaux et distants.
