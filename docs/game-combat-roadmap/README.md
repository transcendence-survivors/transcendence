# Roadmap du système de combat multijoueur

## Objectif

Construire un système de combat automatique, autoritaire côté serveur et extensible, dans lequel l'aura devient une arme au même titre que l'épée, la hache, le staff et l'arc.

Le système doit supporter quatre joueurs, plusieurs armes simultanées par joueur, les arrivées tardives, la latence, la disparition des joueurs et un grand nombre de monstres. Le client affiche les résultats de la simulation mais ne décide jamais des dégâts, des collisions ou des récompenses.

Le code ajouté utilisera des classes, de l'héritage lorsqu'un comportement commun existe réellement, de la composition pour les services transverses et aucun commentaire dans le code. La documentation d'architecture restera dans les fichiers Markdown de ce dossier.

## Décisions structurantes

- Le serveur est l'unique autorité pour les attaques, trajectoires, collisions, dégâts, morts, XP et lifesteal.
- Les cinq armes sont conçues comme des armes automatiques pouvant fonctionner simultanément.
- `Weapon` est la classe de base des armes et `ProjectileWeapon` spécialise les armes à projectile.
- Les entités persistantes sont synchronisées par Colyseus; les impacts ponctuels utilisent des événements groupés.
- Les schémas réseau transportent des données, jamais des objets Babylon.js ni des comportements.
- Les configurations d'armes sont centralisées, typées et validées.
- Le client partage les géométries et matériaux entre instances et utilise des pools pour les effets fréquents.
- Le rendu final ne contient ni light Babylon.js ni shadow map. La perception lumineuse provient du post-process et de matériaux non éclairés.

## Ordre d'exécution

| Étape | Plan | Dépendances | Validation principale |
|---:|---|---|---|
| 1 | [Spécification du gameplay](plans/01-gameplay-specification.md) | Aucune | Valeurs et comportements approuvés |
| 2 | [Contrats partagés](plans/02-shared-contracts.md) | 1 | Sérialisation et types testés |
| 3 | [Configuration des armes](plans/03-weapon-configuration.md) | 1, 2 | Registre validé au démarrage |
| 4 | [Refonte du cœur serveur](plans/04-server-combat-core.md) | 2, 3 | Combat autoritaire générique |
| 5 | [Migration de l'aura](plans/05-aura-migration.md) | 4 | Parité avec l'aura actuelle |
| 6 | [Entités de combat](plans/06-combat-entities.md) | 4 | Cycle de vie et collisions fiables |
| 7 | [Rendu sans lights ni ombres](plans/07-postprocess-lighting.md) | Aucune | Distance au rayon pilote la luminosité |
| 8 | [Épée](plans/08-sword.md) | 5, 6, 7 | Slash frontal synchronisé |
| 9 | [Hache](plans/09-axe.md) | 6, 7 | Vol puis rotation stationnaire |
| 10 | [Staff et boule de feu](plans/10-staff-fireball.md) | 6, 7 | Ciblage et IcoSphere shader |
| 11 | [Arc](plans/11-bow.md) | 6, 7 | Trois flèches synchronisées |
| 12 | [Rendu générique des combats](plans/12-combat-rendering.md) | 6 à 11 | Une vue extensible par comportement |
| 13 | [Pipeline des assets](plans/13-assets.md) | 7 | GLB normalisés et mis en cache |
| 14 | [Statistiques et améliorations](plans/14-upgrades.md) | 3 à 11 | Bonus globaux et niveaux d'armes |
| 15 | [Sécurité réseau](plans/15-network-security.md) | 4 | Aucun dégât dicté par le client |
| 16 | [Tests](plans/16-tests.md) | Toutes les fonctions métier | Tests déterministes et multi |
| 17 | [Performance et recette](plans/17-performance-release.md) | 7 à 16 | Quatre joueurs et charge maximale |

## Avancement

| Étape | Statut | Livrable |
|---:|---|---|
| 1 | Spécification initiale terminée | [Combat gameplay V1](specifications/combat-gameplay-v1.md) |
| 2 | Terminée | Contrats et géométries partagés |
| 3 | Terminée | Registre de configuration validé |
| 4 | Terminée | Cœur de combat autoritaire générique |
| 5 | Terminée | Aura branchée sur les contrats de combat |
| 6 | Terminée | Entités runtime, collisions et cycle de vie déterministes |
| 7 | Implémentée, recette visuelle à faire | Éclairage radial monde sans light ni shadow map |
| 8 | Implémentée, recette visuelle à faire | Slash autoritaire, épée portée et rendu synchronisé |
| 9 | Implémentée, recette visuelle à faire | Hache lancée puis stationnaire, multi-impacts et rendu synchronisé |
| 10 | Implémentée, recette visuelle à faire | Ciblage déterministe, boule de feu guidée et rendu poolé |
| 11 | Implémentée, recette visuelle à faire | Salves autoritaires de trois flèches et rendu interpolé poolé |
| 12 | Implémentée, recette visuelle à faire | Pipeline générique, interpolation, cache d'assets et chargements annulables |
| 13 | Implémentée, recette visuelle à faire | GLB normalisés, registre mesuré, cache partagé et fallback |
| 14 | Terminée | Résolution centralisée des statistiques, améliorations typées et tirages déterministes |
| 15 | Terminée | Protocole sans attaque client, validation des entrées et améliorations autorisées par niveau |
| 16 | Terminée | Tests déterministes serveur, contrats, arrivée tardive et nettoyage du rendu |
| 17 | Automatisée, recette matérielle à faire | Charge maximale, budgets serveur/réseau/rendu et métriques debug |

## Critères globaux de fin

- Tous les dégâts sont reproductibles côté serveur sans Babylon.js.
- Deux clients observant la même room voient les mêmes attaques, cibles, impacts et morts.
- Une arrivée tardive recrée correctement les attaques encore actives.
- Quitter une room ne laisse ni entité serveur, ni mesh, ni observer client.
- Aucun message client ne contient un montant de dégâts ou une cible déclarée comme touchée.
- Aucune light, shadow map ou shadow caster ne subsiste dans la scène de jeu.
- La luminosité dépend de la distance monde au rayon et non de la caméra.
- Les armes et projectiles réutilisent les assets et évitent les allocations par frame.
- Les trois sous-dépôts passent leur typecheck et leurs tests.

## Règles de livraison

Chaque étape est livrée séparément avec ses tests. Une étape dépendante ne commence pas tant que les critères d'acceptation de sa dépendance ne sont pas remplis. Les changements de protocole sont intégrés dans l'ordre `shared-package`, `server`, puis `ui`.
