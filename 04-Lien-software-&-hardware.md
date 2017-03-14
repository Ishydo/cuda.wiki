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

> Question d'examen : c'est quoi la thread divergence en CUDA ? ou exercice code à produire.

## Le warp

> **Un warp = un ensemble de 32 threads**

Ceux qui fabriquent les GPU se fichent des blocs et de la grille, leur objectif c'est de fabriquer du hardware qui exécute au mieux des warps. Un warp est forcément exécuté sur un même MP, il n'est pas cassé sur plusieurs. SI deux threads sont dans le même warp ils seront dans le même block.

> **Le scheduler transforme la grille en warp, puis le warp en lot**

Le MP à la fin va recevoir des lots qui contiennent des warps qui contiennent des threads.

Le scheduler agit à la compilation.

Les lots vont peupler la machine à états qui se trouve sur le GPU. (calcule très très vite)

## Un lot

Maximum possible de 64 warps. Le lot est chargé sur MP et exécuté par ce dernier.

Ẽtats de warp : 

 * Ready
 * Calcul
 * Waiting
 * Finished

Tourne dans ces états. Il faut beaucoup de warps pour que l'on ait toujours quelque chose dans l'état calcul.

## Taux d'efficacité

Algorithmes complexes.

Un lot = une vague, une feuille excel permet de calculer le taux d'efficacité théorique.

On va voir commet calculer.

memset après malloc pour initialiser à 0.

Device:: code completion pour retrouver les noms.



Ray tracing : 

Côté host fabrique de sphères, memory management pour transférer côté device et on calcule ensuite.