# Plan 10 — Staff et boule de feu

## But

Cibler le monstre le plus proche et lancer une boule de feu rendue par IcoSphere et shader.

## Travaux serveur

1. Créer `StaffWeapon extends ProjectileWeapon`.
2. Extraire `TargetingSystem` avec filtrage des monstres morts et distance maximale.
3. Choisir la cible à l'instant du tir avec une règle déterministe en cas d'égalité.
4. Créer une entité avec `targetId` et trajectoire guidée plafonnée.
5. Définir le comportement si la cible meurt ou disparaît.
6. Résoudre l'impact et l'expiration côté serveur.

## Travaux client

1. Attacher le GLB du staff au joueur.
2. Créer une IcoSphere partagée à subdivisions maîtrisées.
3. Créer un shader non éclairé avec cœur emissif, pulsation et bruit animé.
4. Dériver l'animation d'un temps stable et d'une graine d'entité.
5. Utiliser un pool d'instances et un matériau partagé.
6. Composer l'emissif correctement avec le post-process d'obscurité.

## Acceptation

Le serveur et tous les clients suivent la même cible; la boule de feu reste visible dans l'obscurité sans Babylon light et ne crée pas de ressource GPU par tir.
