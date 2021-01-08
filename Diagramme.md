## UML
![Diagramme UML](https://user-images.githubusercontent.com/45404921/104018112-970ddd80-51b9-11eb-9668-9df3c903ad0c.png)

Sur ce diagramme, on y voit trois classes. La classe Composants, qui sont les chiffres et opérations, choisi par l’algorithme et ceux choisi par l’utilisateur. Les composants sont générés à l’initialisation pour l’algorithme, tandis que ceux de l’utilisateur sont générés par la fonction ComposantUtilisateur. Ces composants vont permettre à la classe Calcul de génerer deux résultats, le résultat lié aux composants générés par l’algorithme, et le résultat lié aux composants introduits par l’utilisateur. Pour calculer ces deux résultats, la classe possède deux fonction : calculerAlgo et calculerUser. Ensuite, une autre fonction est présente afin de comparer si les deux résultats sont égaux, verifEgalite. Ces calculs là, influent sur le score et le nombre de vies de la classe Partie. Elle possède deux fonctions permettant de retirer de la vie en cas d’échec et d’ajouter du score en cas de réussite.


## Architectural
![Diagramme Architectural](https://user-images.githubusercontent.com/45404921/104018237-c3295e80-51b9-11eb-9c9f-4cf62cf8316c.png)

