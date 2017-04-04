Les transactions sont soit de 64 octets soit de 128.

Quand un camion sort de chez ikea, il doit être plein. On choisit ici si on veut le remplir de 64 ou 128 octets. 

Il y a une notion de voisinage. Une transaction peut nourrir plusieurs threads. On devrait faire attentino à ce que deux threads atteignent toujours une case voisine.