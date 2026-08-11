# Plan 01 — Spécification du gameplay

## But

Transformer les intentions visuelles en règles déterministes utilisables par le serveur.

## Travaux

1. Définir pour chaque arme les dégâts de base, attaques par seconde, portée, rayon, durée, vitesse, pénétration et nombre maximal d'instances.
2. Confirmer que toutes les armes attaquent automatiquement et que le joueur peut en posséder plusieurs.
3. Fixer l'épée comme secteur frontal défini par une portée et un angle total.
4. Décomposer la hache en phase de vol puis phase stationnaire tournoyante avec ticks de dégâts.
5. Définir le staff comme acquisition du monstre vivant le plus proche dans une portée maximale.
6. Choisir pour la boule de feu un guidage limité, le comportement après disparition de la cible et sa règle d'impact.
7. Fixer les trois angles de l'arc autour de l'orientation autoritaire du joueur.
8. Définir l'aura comme attaque périodique circulaire.
9. Spécifier les règles de double impact, lifesteal, kill credit et partage d'XP.
10. Définir les courbes de niveau et plafonds de sécurité.

## Livrables

- [Spécification gameplay du combat — Version 1](../specifications/combat-gameplay-v1.md)
- Tableau de valeurs versionné.
- Règles d'arrondi et unités communes.
- Scénarios limites utilisables directement comme cas de test.

## État

Spécification initiale rédigée. Les valeurs devront être confirmées par un premier test jouable avant d'être considérées comme équilibrées.

## Acceptation

Chaque attaque doit pouvoir être simulée à partir de l'état serveur et de sa configuration, sans information inventée par le client.
