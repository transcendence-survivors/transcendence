# Plan 14 — Statistiques et améliorations

## But

Faire évoluer les armes sans coupler leurs statistiques à des champs globaux ambigus.

## Travaux

1. Distinguer statistiques globales et statistiques propres aux armes.
2. Créer `WeaponStatResolver` pour combiner base, niveau et bonus.
3. Définir les effets de dégâts, cadence, portée, taille, durée, vitesse, quantité et pénétration.
4. Remplacer les mutations directes par des définitions d'amélioration typées.
5. Ajouter déblocage et montée de niveau des armes au pool.
6. Empêcher une option impossible ou déjà plafonnée.
7. Rendre le tirage déterministe et non destructif pour le pool global.
8. Synchroniser uniquement les résultats nécessaires au HUD et au rendu.
9. Corriger le lifesteal pour utiliser les dégâts effectivement appliqués.

## Acceptation

Deux armes peuvent réagir différemment au même bonus, sans condition sur leur type dans le menu ou le cœur du combat.

## Livraison

Terminée. `WeaponStatResolver` combine configuration, niveau et bonus globaux selon les affinités propres à chaque arme. Les améliorations sont des effets typés, filtrés avant tirage et revalidés avant application. Le tirage serveur est déterministe et ne modifie jamais le pool global. Les armes commencent avec l'aura puis sont débloquées et montées jusqu'à leur plafond via le même pipeline.
