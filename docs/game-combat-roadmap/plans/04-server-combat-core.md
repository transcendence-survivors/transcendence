# Plan 04 — Cœur de combat serveur

## But

Remplacer les managers spécifiques par une orchestration extensible.

## Architecture

- `CombatSystem` orchestre un tick.
- `PlayerLoadout` possède les armes runtime d'un joueur.
- `Weapon` gère identité, cooldown, niveau et calcul des statistiques.
- `ProjectileWeapon` factorise la création des projectiles.
- `WeaponFactory` construit les sous-classes.
- `DamageResolver` applique les dégâts.
- `KillRewardSystem` attribue mort, XP, statistiques et soin.

## Travaux

1. Créer et détruire un loadout avec chaque joueur.
2. Mettre à jour les armes des joueurs vivants à chaque tick.
3. Utiliser une cadence stable avec rattrapage plafonné.
4. Donner un identifiant unique à chaque attaque.
5. Séparer dégâts appliqués et effets secondaires.
6. Garantir une seule résolution fatale par monstre.
7. Calculer le lifesteal à partir des dégâts réellement appliqués.
8. Grouper les événements de dégâts par tick.
9. Réduire `GameRoom` à l'orchestration des systèmes et messages.

## Acceptation

Une fausse arme de test peut infliger des dégâts, tuer un monstre et créditer exactement un joueur sans logique spécifique dans `GameRoom`.
