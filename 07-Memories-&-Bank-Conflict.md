Les transactions sont soit de 64 octets soit de 128.

Quand un camion sort de chez ikea, il doit être plein. On choisit ici si on veut le remplir de 64 ou 128 octets. 

Il y a une notion de voisinage. Une transaction peut nourrir plusieurs threads. On devrait faire attentino à ce que deux threads atteignent toujours une case voisine.

Question d'examen : combien de transaction pour un warp ? 1 transation! car 32 threads dans un warp, 32*4 = 128.

Deux threads voisins, c'est en fonction de leur TID.

Deux threads voisins : indices consécutifs et __même block__. (même MP)

On doit faire du row major local par blocks, on change la décision prise précédemment.

Donc : -> row major local puis row major global.

Choix de la taille d'un block: Excel calculator :) (doit être plus petit que 1024)

8*8 = 64 = 2 warp donc 2 transitions.

## Bancs

Manière dont les données sont déposées physiquement GPU

Si la case 0 et la case 3 appartiennent au même banc on ne peut pas y accéder en parallèle.

Il y a 32 bancs (colonnes) d'une largeur de 4 octets. Le nombre de lignes dépend de la SM.

Accéder au même banc par deux threads induit de la séquentialisation est c'est catastrophique.

Si on a des objets dans la shared memory on risque des bank conflicts. Pour tenter d'y remédier on peut insérer du pdding entre les objets poiur éviter les conflits. Sinon on décompose les sphères par ligne avec leurs propriétés : ligne pour les couleur, ligne pour les rayons, etc.

Question d'examen : bank conflit, quand ça se produit, quand ça se produit pas?

Connaître les pires cas et comment les résoudre pour obtenir un cas idéal.

