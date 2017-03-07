Pour passer d'OMP à CUDA au iveau du code de **math**, on peut copier coller et simplement ajouter __device__ avant les méthodes. Tout le reste reste fixe.

* Extension des fichiers et includes -> cpu devient gpu | cpp devient cu (cu quand quand symbôles cabalistiques)
* Provider : définir tailles de grilles
* Math : copier coller et ajouter les __device__