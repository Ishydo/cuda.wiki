## Introduction

CUDA est un incubateur, toutes les expériences et avancées sont d'abord implémentées pour CUDA avant de l'être pour OpenCL.

> HPC - High Performance Computing

Généralement quand on fait CUDA ou OpenGL c'est qu'on veut de la performance. Une préférence pour CUDA car on peut l'adapter au matériel ! Par contre si on change de matériel, le code optimisé ne fonctionnera plus.

> OpenCL c'est la java du GPU. - Write once, run everywhere.
> CUDA c'est le C du GPU. - Ultra performant.

Cependant, entre les deux mondes le modèle de programmation reste le même, c'est ce que l'on veut apprendre !

On doit choisir les outils adaptés à nos besoins.

## Le modèle de programmation

Basé sur des threads puisque l'on fait du parallélisme. Ces threads sont cachés dans une grille.

En GPU les threads sont cachés dans un arbre, donc organisés de manière hiérarchique.

Le premier niveau hiérarchique est la grille. Chaque case de la grille est un **bloc**.

Dans le bloc on a des cases qui sont des threads.

> Les threads sont cachés dans des blocs qui sont cachés dans une grille.

La grille n'est pas forcément carrée ! Elle peut être

* 1D
* 2D
* 3D

Un block n'est pas forcément carré ! Il peut être

* 1D
* 2D
* 3D

Pour des raisons pédagogiques on va faire le choix de travailler en 2D pour la grille et 2D pour les blocks.

Un avantage est que c'est **nous** qui pouvons faire le choix de l'architecture.

> Le choix de grille est fondamental pour les performances.

_Le pire choix peut être 1D / 1D avec à chaque fois une ligne et une colonne_

## Nomenclature

dim3
* x
* y
* z

**gridDim**
**blockDim**
**blockIdx**
**threadIdx**

Toutes de type dim3

> Note : le z vaut 1 (et non 0) sinon la plaque 2D n'existerait pas !

Pour trouver le nombre de threads (capital dans le pattern entrelacement) 
* (gridDim.x * gridDim.y * gridDim.z) * (blockDim.x * blockDim.y * blockDim.z)

Pour trouver le TID, on doit **choisir** un parcours !

Combien de façons de parcourir les threads ? nbthreads factoriel.

**Question d'examen** : Trouver la formule permettant de retrouver le TID étape par étape.
Voir photo.

## 2. Architecture matérielle derrière

On a CPU / RAM / GPU / GRAM

* Reliés par un bus PCIexpress (16 * 16 Gen3) : **18 Gb/s**
* Pour la RAM : **50Gb/s**
* Pour la GRAM : **350Gb/s**

Paradigme : on est en mode client-serveur et on veut éviter de faire transiter des infos entre les deux car c'est un *goulet d'étranglement* !

LE chef d'orchestre est toujours le client (CPU). Le serveur ne fait que d'attendre.

## 3. Trois portons de code

Côté hôte, côté device et interaction entre les deux.

CUDA c'est un **compilateur** : nvcc.

* gcc linux
* visual win

Syntaxe:
```cpp
__host__void m() { k <<< dg, db >>> (); } // Host
__device__ void a() {} // Device
__global__ void k() { a() } // Device (point d'entrée) k pour kernel cuda
```

Le host va appeler méthode globale.
Une méthode device tourne sur le device et a été appelée par le device.
Une méthode globale tourne sur le device mais a été appelée par le host.

