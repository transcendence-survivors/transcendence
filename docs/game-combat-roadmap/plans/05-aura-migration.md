# Plan 05 — Migration de l'aura

## But

Faire de l'aura la première implémentation réelle de `Weapon`.

## Travaux

1. Créer `AuraWeapon extends Weapon`.
2. Migrer rayon, dégâts, cadence et cooldown vers la configuration et l'état d'arme.
3. Réutiliser `DamageResolver` pour chaque monstre dans le rayon.
4. Conserver un seul impact par cycle d'aura et par monstre.
5. Synchroniser un compteur ou une séquence d'activation pour l'onde visuelle.
6. Lire l'aura depuis le loadout côté client.
7. Comparer les résultats avec l'implémentation actuelle.
8. Retirer `AuraManager`, `player.aura` et `auraCooldownS` après validation.

## Acceptation

Portée, cadence, dégâts, multi-joueurs et rendu restent fonctionnellement équivalents, mais utilisent le système générique.
