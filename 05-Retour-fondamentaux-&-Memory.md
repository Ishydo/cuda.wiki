Le bloc blanc est exécuté pour chaque thread.

Chaque ligne côté device est exécutée par tous les threads.

Type simple contigu en mémoire. 


## Les arguments de __global__

On fait un sizeof pour chacun donc il faut les passer correctement.

Si les éléments sont contigus (donc pas de pointeur) on peut passer sans soucis car le sizeof donnera juste la plage qu'il faut (pas autre chose dedans).

Donc on ne peut pas passe run pointeur float* ptrTab car le sizeof donnera juste la taille d'un pointeur et pas de tous les éléments.

const C& c -> aucun sens et paradigme client serveur donc forcément copie (avec cette syntaxe on souhaite l'éviter)! Deux espaces mémoire partagés.

## Memory Management important !

Toujours faire attention même si c'est chiant à faire.

## Choix de grille

Le chox de la grille nécessite du tuning pour optiiser les performances. Elle dépend du matériel.

Le GPU exécute des lots. Les lots sont des ensembles de warps. La taille max d'un lot est de 64 (dépend du GPU mais ici CUDA2).

Un warp c'est un ensemble de threads. La dimension d'un warp est de 32 threads. 

Deux threads du même warp viennent du même bloc. Pas forcément l'inverse.

## Memory

### ConstantMemory : 

Rapide mais pas dans tous les cas de figure, dans un seul en fait : le broadcasting.

Broadcasting : quand tous les threads en même temps demandent la même ressource, même octet.

Dans le raytracing tous les pixels vont demander des informations communes. Est-ce du broadcasting ? Pas vraiment, la première partie oui mais pas la deuxième.

Les plus malins emploieront la constant memory que au début de l'algorithme.

### Shared Memory

Élément compliqué. Fait pour des tableaux en pratique.

Déclarer de la shared memory : 

```
extern __shared__ float tab[];
```

On ne met **rien** dans les crochets du tableau. Car déclarée ailleurs. Le nombre de cases du tableau est défini à l'extérieur côté host. Chaque thread pourra accéder au tableau car il est déclaré. Par contre il est instancià à l'appel du kernel quand on spécifie sa dimension. Il y a une instance par block.

```
___host___ void h()
{
size_t sizeOctet = 
k <<<dg, db, sizeOctect>>>(  );
}

On veut copier global memory en share memory. Et de manière parallèle.

```
__device___ void copyGMtoSM(float* ptDevTabGM, float* ptrDevTabSM, int n)

while(s > ){
const int TID
const int NB_THREAD

int s = 
ptrDevTabSM[ ] = ptrDevTabGM[ ];
s+= 
}
```

Sphères côté host, copier share memory en device.

Prendre raytracing et implémenter en syntaxe memory.