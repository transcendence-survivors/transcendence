# Plan 03 — Configuration des armes

## But

Rendre l'ajout et l'équilibrage d'une arme indépendants du moteur de combat.

## Travaux

1. Définir une configuration commune avec cadence, dégâts, portée et niveau.
2. Définir des configurations spécialisées pour aura, secteur, projectile, zone persistante et ciblage.
3. Créer `WeaponConfigRegistry` avec lecture immutable.
4. Valider nombres finis, valeurs positives, angles, durées et limites d'instances.
5. Séparer valeurs de gameplay, valeurs réseau et valeurs purement visuelles.
6. Ajouter un mécanisme de version pour éviter une incompatibilité silencieuse.
7. Prévoir les multiplicateurs de niveau sans muter les valeurs de base.

## Acceptation

Une configuration invalide bloque explicitement le démarrage et aucune caractéristique d'arme n'est dispersée dans les systèmes.
