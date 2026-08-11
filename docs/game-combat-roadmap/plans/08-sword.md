# Plan 08 — Épée

## But

Créer un slash frontal instantané, autoritaire et visible par tous.

## Travaux

1. Créer `SwordWeapon extends Weapon`.
2. Capturer position et orientation serveur lors du déclenchement.
3. Construire un secteur avec portée, angle et marge de hitbox configurables.
4. Évaluer chaque monstre vivant une seule fois par slash.
5. Produire une entité visuelle brève ou un événement séquencé.
6. Attacher le GLB de l'épée aux joueurs locaux et distants.
7. Afficher un arc orienté sans utiliser de light.
8. Synchroniser son animation sur la séquence d'attaque.
9. Tester les bords du secteur, la rotation et les attaques simultanées.

## Acceptation

Aucune cible derrière le joueur n'est touchée, chaque cible valide ne reçoit qu'un impact et tous les clients voient la même orientation.
