Format des images :
La seule structure qui existe ce sont les tableaux mono dimensionnels pour stocker l'image.


Dans notre esprit ce sont des matrices.

6factoriel possibilités de passer d'une à l'autre.


PArmi elles : 	raw major
		column major

On va travailler selon format raw major.

On va travailler en uchar4 (unsigned char 4)

X : R
Y : G
Z : B
W : A : Toujours 255 pour voir quelque chose

i : ligne : hauteur : varie sur h
j : colonne : largeur : varie sur w


L'indice "réel" de la structure mono sera s (variable de travai).

Pour calculer les FPS on va faire du rendu sans image (le server est trop loin, on calculerait la bande passante).

OMP Spécification des industriels pour passer en une ligne de séquentiel en parallèle.
