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

