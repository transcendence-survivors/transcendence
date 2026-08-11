# Plan 02 — Contrats partagés

## But

Créer un protocole unique pour le serveur et le client.

## Travaux

1. Introduire `WeaponKind`, `CombatEntityKind`, `CombatEntityPhase` et les types d'événements.
2. Créer les schémas `WeaponState` et `CombatEntity` avec identifiants, propriétaire, position, direction, phase et séquence de création.
3. Ajouter au joueur une collection synchronisée d'armes et au jeu une collection d'entités de combat.
4. Étendre les impacts avec l'arme, le propriétaire et l'entité source.
5. Centraliser les noms de messages Colyseus.
6. Exporter tous les contrats depuis le point d'entrée public.
7. Éliminer les imports client et serveur vers des chemins internes du package partagé.
8. Créer des fonctions pures pour cercle, secteur, segment, distance et rotation.
9. Vérifier que les champs runtime privés ne sont pas synchronisés.

## Acceptation

Les deux consommateurs compilent sur le même contrat et les schémas peuvent représenter toutes les armes sans champ Babylon.js.
