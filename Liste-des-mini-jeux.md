# Mini-jeux

## Éclate Ballon 
### Description du jeu
Au début de la partie, le joueur est placé face à un ballon, non rempli d'air.
L'objectif de ce mini-jeu pour l'utilisateur est de faire éclater ce ballon en le gonflant assez de fois : pour envoyer une impulsion d'air au ballon, le joueur doit tout d'abord préparer cette action.
Pour augmenter la difficulté, le ballon ne cesse de se dégonfler au fil du temps. Vous ne devez donc jamais cesser de pomper !

### Commandes (détection de mouvements activée)

* Haut - Préparation d'envoi d'air
* Bas - Envoyer l'air préparé au ballon

## Labyrinthe 
### Description du jeu
Dans ce mini-jeu, l'utilisateur contrôle une surface rectangulaire, trouée en son centre, sur laquelle se trouve une bille à l'entrée d'un labyrinthe.
Le principe du jeu est simple : le joueur doit diriger la bille vers l'arrivée du labyrinthe symbolisée par le trou au sein de la surface de jeu le plus rapidement possible.
La bille ne peut tomber de la surface de jeu, tout comme elle ne peut pas traverser les murs du labyrinthe, ni passer au dessus de ceux-ci. Le plateau de jeu ne peut être penché qu'assez légèrement dans tous les sens pour permettre le déplacement de la bille sur la surface : le joueur ne peut donc pas retourner le plateau par exemple.

### Commandes (détection de mouvements désactivée)

* Stick - Pencher le plateau
* Bouton Flèche Droite (ou X) - Activer la détection de mouvements

### Commandes (détection de mouvements activée)

* Joycon - Pencher le plateau
* Bouton Flèche Gauche (ou B) - Désactiver la détection de mouvements

## Tampon 
### Description du jeu
Cette fois-ci, l'utilisateur contrôle un tampon, se trouvant sur une surface initialement complètement blanche.
En effectuant un saut, la surface se trouvant en dessous du tampon avant l'action se colore : il s'agit de la trace laissée par l'objet contrôlé par le joueur.

### Commandes (détection de mouvements activée)

* Mouvement circulaire (Joycon droit) - Modifier l'orientation du tampon
* Bouton "Flèche haute" - Faire sauter et bouger le tampon une seule fois

## Chamboule Tout
### Description du jeu
Dans ce mini-jeu, le joueur contrôle un canon qui peut tirer des projectiles. Avec les projectiles, il doit déséquilibrer les structures cibles pour qu'elle tombe hors de la zone.

### Commandes

* Stick - Déplacer le canon
* Bouton Flèche Droite (ou X) - Tirer projectiles

## Gravity
### Description du jeu
Le joueur contrôle la caméra du jeu avec un viseur et doit aider une balle à suivre correctement son chemin. Pour cela le joueur doit chercher les différents éléments amovibles qu'il peut activer pour qu'ils se placent sur le chemin de la balle et l'amène jusqu'à sa destination.

### Commandes

* Stick - Déplacer viseur
* Bouton Flèche Droite (ou X) - Activer éléments visés

## Punching Ball 
### Description du jeu
L'utilisateur est, pour ce mini-jeu, placé devant une capsule, représentant un Punching Ball.

Pour pouvoir taper sur le Punching Ball, le joueur doit d'abord sélectionner la face qu'il veut frapper (mode ORIENTATION), puis la zone précise (mode POINTING) et enfin la force d'impact (mode PUNCHING)

### Commandes

* Bouton A (Joycon droit) - passer au mode suivant.
* Bouton B (Joycon droit) - revenir au mode précédent.
* Bouton A (Mode PUNCHING uniquement) - sélection de la force de frappe.
* Bouton “Flèche haute” / Bouton “Flèche bas” (Joycon gauche, mode POINTING uniquement) - déplacer l’objet joueur sur la surface du Punching Ball.

## Pinball 
### Description du jeu
Très fortement inspiré du jeu vidéo 3D Pinball : Space Cadet, le joueur peut influer le mouvement d'une bille sur la surface de jeu.

Pour cela, l'utilisateur doit d'abord faire sortir la bille de la zone de lancement par le biais du support de bille, en le rétractant puis en laissant ce support revenir à sa position d'origine, propulsant la bille au passage.

Une fois ceci fait, la bille peut entrer en contact avec un bumper, ce qui fait repousser la balle. En passant sous un téléporteur connecté avec au moins un autre (dans le mini-jeu : ils ont la même couleur), la bille est déplacée vers le destinataire.

Quel que soit le nombre de connexions du téléporteur émetteur, le passage de la balle en dessous déclenche le changement de couleur de ce téléporteur, afin d'espérer avoir de nouvelles connexions.

Afin d'éviter la fin de partie, le joueur contrôle deux bras, avec lesquels il peut propulser la bille si cette dernière est sur un des deux bras.

Si la balle atteint la zone se trouvant sous les bras, la boule est téléportée à sa position initiale, sur le support de bille.

### Commandes

* Bouton ZL enfoncé (Joycon gauche) : faire bouger le bras gauche.
* Bouton ZL relâché : retour du bras gauche vers sa position d’origine.
* Bouton ZR enfoncé (Joycon droit) : faire bouger le bras droit.
* Bouton ZR relâché : retour du bras droit vers sa position d’origine.
* Bouton A enfoncé (Joycon droit) : rétracter le support de bille.
* Bouton A relâché : retour du support vers sa position d’origine.

N. B. : Toutes les actions suscitées (exceptée la dernière) peuvent être annulées à tout moment lors de leur animation : par exemple, si le support de bille est en train d'être rétracté, il est possible d’inverser le mouvement en appuyant sur la touche A.

## Jeu de la vie 
### Description du jeu
Ce jeu vise à démontrer le gain de performances obtenu, en activant l'option GPU Instancing sur le matériau des objets de jeu.

Pour cela, l'utilisateur contrôle un cube, dont il peut modifier son matériau. Après avoir fait son choix et avoir sélectionné le nombre de générations à générer, le joueur peut créer un clone de l'objet qu'il contrôle et pendant X générations, d'autres clones vont se générer autour du clone père, de telle sorte qu'ils soient tous attenants à une face à chaque fois différente du cube père.

S'il veut de nouveau modifier le matériau de son objet ou la valeur du nombre de générations à générer, l'utilisateur doit au préalable supprimer toutes les copies qu'il a créé.

### Commandes

* Stick gauche vers le haut : déplacer le cube vers l’avant.
* Stick gauche vers le bas : déplacer le cube vers l’arrière.
* Stick gauche vers la gauche: déplacer le cube vers la gauche.
* Stick gauche vers la droite : déplacer le cube vers la droite.
* Stick droit vers le haut : déplacer le cube vers le haut.
* Stick droit vers le bas : déplacer le cube vers le bas.
* Stick droit vers la gauche: effectue une rotation du cube sur la gauche.
* Stick droit vers la droite : effectue une rotation du cube sur la droite.
* Bouton X (Joycon droit, aucun clone créé) : changer le matériau du cube.
* Bouton “Flèche haute” (Joycon gauche, aucun clone créé) : incrémenter le nombre de générations de fils à produire (tant que cette valeur n’a pas atteint le maximum, fixé à 8).
* Bouton “Flèche bas” (Joycon gauche, aucun clone créé) : décrémenter le nombre de générations de fils à produire (tant que cette valeur n’a pas atteint le minimum, fixé à 0).
* Bouton A (Joycon droit) : création d’une copie du cube.
- Bouton B (Joycon droit) : supprimer toutes les copies générées.