Schéma de GPU.

MP = Multi processeur

Dans nu GPU : Il y a une mémoire globale, une mémoire SM (shared Memory) qui se trouve dans le GPU et qui est partagée par les coeurs. Même chose pour le deuxième MP. Ils ne peuvent accéder à la mémoire partagée de l'autre.

On devra apprendre à jouer avec tout ça.

## Pyramide

Registre = 64 ko
Shared Memory = 48ko
Global Memory = 24Go

## Générations NVIDIA

Tessla
Fermi
Kepple
Maxwell
Pascal (ajd) http://www.nvidia.com/object/gpu-architecture.html

Derrière chacun de ces noms se cache une architecture GPU radicalement différente des précédents. Tandis que depuis 40 ans l'architecture des CPU n'a pas changé.

Pour ce cours on a des Maxwell M6000.

## Faire le lien entre ce matériel et software

MP : 24 * 192 = 4608

Software : 
 * Grid
 * Block
 * Thread

Hardware : 
 * GPU
 * MP
 * Core

## Heuristiques de choix des valeurs

-------

> Si on a 24 multiprocesseurs, prévoir 24 ou un multiple de 24 blocks.

**Heuristique 1 :** |block| % |MP| = 0

-------

-------

> Si on a 192 coeurs, prévoir 192 ou un multiple de 192 threads par blocks.

**Heuristique 2 :** |thread/block| % |core/MP| = 0

-------

## SIMT / SIMD

Single Instruction Multiple Thread

Dans le cours on ne fait pas la différence même s'il y en a.

MP est SIMD.

## Thread divergence

À éviter à tout prix, c'est quand les threads ne font pas tous la même chose. 

Le pire des cas est quand ils font tous quelque chose de différent.
