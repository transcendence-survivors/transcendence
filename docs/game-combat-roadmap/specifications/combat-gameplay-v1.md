# Spécification gameplay du combat — Version 1

## Statut

Cette spécification constitue la base d'implémentation de la première version du système de combat. Les valeurs sont des valeurs initiales d'équilibrage. Elles pourront être ajustées sans modifier l'architecture.

## Boucle de combat

- Chaque joueur commence avec l'aura au niveau 1.
- L'épée, la hache, le staff et l'arc sont obtenus par les choix de level-up.
- Toutes les armes acquises attaquent automatiquement et simultanément.
- Une arme peut atteindre le niveau 5.
- Une arme possédée ne peut pas être obtenue une seconde fois; la même option devient une montée de niveau.
- Le serveur déclenche toutes les attaques.
- Le joueur ne transmet aucune commande contenant une cible, un impact ou des dégâts.
- L'orientation autoritaire du joueur détermine les attaques frontales.
- Les attaques sont suspendues quand le joueur est mort.
- Les entités déjà lancées restent actives après la mort du joueur jusqu'à leur expiration.
- Les entités sont immédiatement supprimées si leur propriétaire quitte la room.

## Unités communes

| Grandeur | Unité |
|---|---|
| Distance | unité monde Babylon |
| Temps | seconde |
| Vitesse | unité monde par seconde |
| Angle de configuration | degré |
| Angle de simulation | radian |
| Cadence | attaque par seconde |
| Cooldown | seconde |
| Dégâts | point de vie |

Tous les calculs serveur utilisent des secondes et des radians. Les degrés ne sont utilisés que dans les fichiers de configuration lisibles.

## Statistiques globales

| Statistique | Valeur initiale | Effet |
|---|---:|---|
| Puissance | 1.00 | Multiplie les dégâts de toutes les armes |
| Vitesse d'attaque | 1.00 | Multiplie la cadence de toutes les armes |
| Portée | 1.00 | Multiplie les distances et rayons offensifs |
| Vitesse de projectile | 1.00 | Multiplie la vitesse des projectiles |
| Durée | 1.00 | Multiplie la durée des zones persistantes |
| Projectiles supplémentaires | 0 | Ajout futur, sans effet dans la version 1 |
| Pénétration supplémentaire | 0 | Ajout futur, sans effet dans la version 1 |

Les multiplicateurs sont appliqués aux valeurs de configuration après le niveau de l'arme. Une cadence finale doit rester strictement positive. Les valeurs finales sont plafonnées par les limites de sécurité de cette spécification.

## Formules

```text
finalDamage = baseDamage × weaponLevelDamage × playerPower
finalAttackRate = baseAttackRate × weaponLevelAttackRate × playerAttackSpeed
finalRange = baseRange × weaponLevelRange × playerRange
finalProjectileSpeed = baseProjectileSpeed × playerProjectileSpeed
finalDuration = baseDuration × weaponLevelDuration × playerDuration
cooldown = 1 / finalAttackRate
```

Les dégâts sont conservés en nombres décimaux pendant la simulation. Le HUD arrondit uniquement leur affichage à l'entier le plus proche.

## Progression commune

| Niveau | Dégâts | Cadence | Portée | Durée |
|---:|---:|---:|---:|---:|
| 1 | ×1.00 | ×1.00 | ×1.00 | ×1.00 |
| 2 | ×1.20 | ×1.00 | ×1.00 | ×1.00 |
| 3 | ×1.20 | ×1.15 | ×1.00 | ×1.00 |
| 4 | ×1.45 | ×1.15 | ×1.15 | ×1.00 |
| 5 | ×1.70 | ×1.30 | ×1.15 | ×1.20 |

Cette table est la progression par défaut. Une arme peut surcharger une colonne lorsqu'une amélioration propre est indiquée dans sa section.

## Aura

### Valeurs de base

| Propriété | Valeur |
|---|---:|
| Dégâts par pulsation | 5 |
| Cadence | 1.00 |
| Rayon | 6.00 |
| Nombre maximal d'instances | 1 par joueur |

### Comportement

1. À la fin du cooldown, le serveur capture la position autoritaire du joueur.
2. Chaque monstre vivant dont le centre est dans le cercle reçoit un impact.
3. Un monstre ne reçoit qu'un impact pendant une même pulsation.
4. Une séquence d'activation est incrémentée pour synchroniser l'onde visuelle.
5. Le déplacement du joueur après le déclenchement ne déplace pas rétroactivement la pulsation.

### Progression propre

Au niveau 4, le multiplicateur de portée commun porte le rayon à `6.90` avant bonus globaux. Au niveau 5, la durée n'a aucun effet sur l'aura.

## Épée

### Valeurs de base

| Propriété | Valeur |
|---|---:|
| Dégâts | 18 |
| Cadence | 1.25 |
| Portée | 4.50 |
| Angle total | 100° |
| Durée visuelle | 0.25 |
| Nombre maximal d'instances visuelles | 2 par joueur |

### Comportement

1. Le slash utilise la position et l'orientation autoritaires du joueur au déclenchement.
2. La zone de frappe est un secteur horizontal centré devant le joueur.
3. Le test utilise le centre du monstre augmenté de son rayon de hitbox.
4. Chaque monstre peut être touché une fois par slash.
5. Le slash ne suit pas le joueur après son déclenchement.
6. La durée visuelle ne prolonge pas la fenêtre de dégâts.

### Cas frontière

- Une cible exactement sur la portée ou l'angle limite est touchée.
- Une cible dont le centre est derrière le joueur n'est jamais touchée.
- Une rotation reçue après le déclenchement s'applique seulement au slash suivant.

## Hache

### Valeurs de base

| Propriété | Valeur |
|---|---:|
| Dégâts par tick | 12 |
| Cadence de lancement | 0.25 |
| Vitesse de vol | 14.00 |
| Distance de vol | 8.00 |
| Rayon de contact | 2.25 |
| Intervalle de dégâts | 0.50 |
| Durée stationnaire | 3.00 |
| Vitesse visuelle de rotation | 720°/s |
| Nombre maximal d'instances | 2 par joueur |

### Comportement

1. La hache part devant le joueur selon son orientation autoritaire.
2. Elle vole en ligne droite jusqu'à la distance prévue.
3. Sa hauteur suit le terrain avec un offset visuel constant.
4. À destination, elle passe en phase stationnaire et tourne sur elle-même.
5. Elle inflige des dégâts circulaires toutes les `0.50` secondes.
6. Un monstre ne peut subir qu'un impact par intervalle de la même hache.
7. La hache expire à la fin de sa durée stationnaire.

### Limite d'instances

Si un lancement doit dépasser la limite, la plus ancienne hache du joueur expire avant la création de la nouvelle.

## Staff et boule de feu

### Valeurs de base

| Propriété | Valeur |
|---|---:|
| Dégâts | 24 |
| Cadence | 0.65 |
| Portée d'acquisition | 30.00 |
| Vitesse | 18.00 |
| Rotation maximale | 240°/s |
| Rayon de collision | 0.65 |
| Durée maximale | 3.00 |
| Pénétration | 0 |
| Nombre maximal d'instances | 4 par joueur |

### Ciblage

1. Le serveur choisit le monstre vivant ayant la plus petite distance horizontale au joueur.
2. En cas d'égalité à `0.001` unité près, l'identifiant lexicalement le plus petit gagne.
3. Sans cible dans la portée, le cooldown n'est pas consommé et aucun projectile n'est créé.

### Trajectoire

1. La boule de feu démarre au point d'émission du staff dérivé de la position du joueur.
2. Elle tourne progressivement vers sa cible dans la limite de `240°/s`.
3. Elle avance à vitesse constante.
4. Si la cible disparaît, elle conserve sa dernière direction et n'acquiert pas de nouvelle cible.
5. Elle disparaît au premier impact ou à la fin de sa durée.

### Rendu

La boule de feu est une IcoSphere non éclairée. Son shader fournit le cœur, la pulsation, le bruit et l'emissif. Aucun projectile ne crée de light Babylon.js.

## Arc

### Valeurs de base

| Propriété | Valeur |
|---|---:|
| Dégâts par flèche | 10 |
| Cadence de salve | 1.00 |
| Flèches par salve | 3 |
| Angles | -12°, 0°, +12° |
| Vitesse | 28.00 |
| Durée maximale | 1.50 |
| Rayon de collision | 0.25 |
| Pénétration | 0 |
| Nombre maximal d'instances | 12 par joueur |

### Comportement

1. Les trois flèches partagent un identifiant de salve.
2. Les directions sont calculées depuis la même orientation serveur capturée.
3. Chaque flèche avance indépendamment en ligne droite.
4. Une flèche disparaît au premier impact, à la fin de sa durée ou en quittant la zone jouable.
5. Deux flèches d'une même salve peuvent toucher le même monstre si leurs hitboxes le rencontrent réellement.

## Dégâts et récompenses

1. Les monstres n'ont pas d'armure dans la version 1.
2. Les dégâts appliqués sont limités aux points de vie restants pour le calcul du lifesteal.
3. Le joueur dont l'impact fait passer la vie à zéro obtient le kill et l'XP.
4. Deux impacts fatals dans le même tick sont ordonnés par identifiant d'attaque croissant.
5. Le premier impact résolu obtient le kill; les suivants sont ignorés.
6. Le lifesteal est appliqué pour chaque impact non nul, y compris non fatal.
7. Le soin vaut `appliedDamage × lifestealRatio`.
8. Le soin ne dépasse jamais la vie maximale.

## Cooldowns

- Une arme nouvellement acquise commence avec un cooldown complet.
- Une arme existante au spawn commence avec un cooldown complet.
- Une augmentation de cadence conserve la progression relative du cooldown en cours.
- Le serveur autorise au maximum quatre déclenchements de rattrapage par arme et par tick.
- Au-delà, le cooldown est replacé sur une période complète.
- Un `dt` négatif, nul ou non fini ne modifie aucun cooldown.

## Limites de sécurité

| Limite | Valeur |
|---|---:|
| Joueurs par room | 4 |
| Armes équipées par joueur | 5 |
| Niveau maximal d'une arme | 5 |
| Cadence finale maximale | 8 attaques/s |
| Projectiles actifs par joueur | 32 |
| Entités de combat actives par room | 128 |
| Impacts groupés par tick | 256 |
| Rattrapages par arme et par tick | 4 |
| Durée maximale d'une entité | 10 s |

Une création dépassant une limite expire d'abord l'entité compatible la plus ancienne du même propriétaire. Si aucune entité ne peut être remplacée, la création est refusée sans décaler le cooldown une seconde fois.

## Multijoueur et réplication

- Les cooldowns complets restent privés au serveur.
- L'inventaire, le type, le niveau et la séquence d'activation sont synchronisés.
- Les projectiles persistants synchronisent position, direction, phase, propriétaire, cible éventuelle et expiration.
- Le client interpole les positions sans effectuer de collision.
- Une arrivée tardive affiche les entités encore actives à leur état courant.
- Les effets déjà terminés avant l'arrivée ne sont pas rejoués.
- Les événements d'impact sont groupés une fois par tick.
- Tous les clients dérivent les animations continues depuis le même instant de création serveur.

## Relation avec la lumière

- Aucun effet de combat ne dépend d'une light Babylon.js.
- L'aura, le slash et la boule de feu produisent des contributions emissives.
- Le post-process calcule l'obscurité depuis la distance monde au rayon.
- Les effets emissifs restent perceptibles dans l'obscurité sans éclairer physiquement les autres objets.
- La lisibilité d'un projectile ne change pas selon le client qui l'observe.

## Scénarios d'acceptation

### Aura

- Deux monstres dans le rayon et un hors du rayon produisent exactement deux impacts.
- Deux joueurs avec une aura peuvent toucher le même monstre dans le même tick.

### Épée

- Une cible devant sur la limite est touchée.
- Une cible derrière à une unité n'est pas touchée.
- Tourner juste après le déclenchement ne déplace pas le slash existant.

### Hache

- La phase stationnaire commence à la distance configurée.
- Un monstre restant dans la zone reçoit un impact par intervalle, pas par tick serveur.
- Une troisième hache remplace la plus ancienne si la limite reste fixée à deux.

### Staff

- Le monstre le plus proche est choisi indépendamment de l'ordre de la collection.
- La disparition de la cible ne provoque pas de changement de cible.
- Une boule de feu ne traverse pas sa première cible.

### Arc

- Une salve crée exactement trois flèches avec les trois angles prévus.
- Chaque flèche disparaît après son premier impact.
- La cadence dépend du serveur et non du framerate client.

### Résolution simultanée

- Deux attaques fatales donnent un seul kill et une seule récompense d'XP.
- Le lifesteal utilise les dégâts restants lorsque les dégâts théoriques dépassent la vie du monstre.

### Cycle de vie réseau

- Quitter la room supprime toutes les entités appartenant au joueur.
- Un client arrivant pendant la phase stationnaire d'une hache la voit au bon endroit et avec le bon temps restant.
- Une suppression reçue pendant le chargement d'un GLB ne crée aucun objet fantôme.

## Points à réévaluer après le premier test jouable

- Dégâts et rayon de l'aura face à la densité réelle des monstres.
- Durée stationnaire et limite d'instances des haches.
- Sensation du guidage de la boule de feu.
- Écart angulaire de l'arc selon la distance moyenne de combat.
- Lisibilité du slash et des projectiles dans la pénombre.
- Charge réseau générée par douze flèches simultanées par joueur.
