# Administration examen

Examen de module couplé avec traitement d'image.

Question TI, Question TPD. Sans rien pour la partie Traitement parallèle de données -> OMP / CUDA / Fonctionnel

(Questions principales CUDA et fonctionnel), OMP plutôt à utiliser. CODER! Entraîner papier crayon des bouts de code.

Memory Management (Shared Memory maîtriser)
TID local ou global -> Expliquer qu'est-ce qui est quoi.
Notion de lot
Kernel
Code Host / Device
Concept ou code à produire

Pas questions de maths ni spécifiques sur les TP.

(Petits gradients questions classiques d'examens)

Examen pas là pour planter.

-------

# Fonctionnel

Interface fonctionnelle
Stream

Cela mis ensemble donne de la programmation fonctionnelle

Interface fonctonnelle, on a vu les lambdas : 

() -> action
input -> corps du code
(v1, v2) -> {a1, a2}

**INFÉRER** tout ce qu'on a pas mis

Classe interne anonyme
Methode
Types
Return

On enlève tout type de syntaxe, jusqu'à une syntaxe minimale. Il y a donc plusieurs syntaxes.

Sémantique

* Runnable
* Comparator
* ActionListener

Nouvelles (>= J8)

(billet de triche pour examen)

* Predicate<T> sert à FILTRER
* Function<T1, T2> sert à extraire attribut MAP
* Consumer<T> sert à faire une action dessus (terminal) sur place FOREACH
* BinaryOperator<T> sert à faire des REDUCTION 

Il faut les connaître.

Distribué : sur plusieurs machines.
Parallèle : sur une seule machine.

```
Function<Maison, Integer> function = Maison::getPrix; // Ce n'est pas un appel à méthode statique
BinaryOperator<Integer> operator = Integer::sum; // C'est un opérateur qui fait référence à une méthode
```

```
Integer[] tab = { 1, 2, 3 }; // Tableau n'est pas un objet en java
List<Integer> list = Arrays.asList(tab); // asList et non toList ;)
```

Examen : 3 façon s de faire de la réduction en prog fonctionnelle en java ?
