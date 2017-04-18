Structure:

Objet carré
carré.run

R v = carré.getResult()

## Programmation à état rappel

Nouveau paradigme de programmation. Critique du paradigme de classes abstraites et héritées. On a donc l'apparition de ce nouveau paradigme. 

Programmation à états:

Graphic2D grid;
grid.setColor(Red) // Etat à rouge, tout ce qui vient ensuite sera rouge
grid.draw(line) // Ligne rouge
grid.setColor(Green)
grid.draw(Circle) // Cercle vert

On supprime des attributs de la programmation objet pour avoir des états.

En OpenGL on a des milliers d'états. Souvent utilisé en inforgraphie.

Pour passer en multi GPU:

setDevice(0)
k<<<dg, db>>>()
setDevice(1)
k<<<dg, db>>>()
setDevice(2)
k<<<dg, db>>>()
cudaMalloc()

Pour passer ceci en parallèle on va faire de l'OMP.

## Réduction OMP

1 -> MULTI GPU SEQUENTIEL DANS LA METHODE RUN
2 -> ENSUITE AJOUTER LA COUCHE PARALLELE OMP

Pour valider: résultat doit être correct
