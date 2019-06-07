Cours de Génie logiciel
<br />Tjoa Baiardi (Professeur O. Hüsser)
<br />Haute-école ARC
<br />Neuchâtel, Suisse
____________________________________________
EXERCICE Git / GitHub
<br />Données de l'exercice

1. Créer un dépôt local avec Git
2. Commencer le projet de la page suivante avec votre langage / IDE
3. Définir les fichiers à ne pas versionner (.gitignore)
3. A chaque ajout de fonctionnalité (design pattern) faire un essai pour valider, puis commiter le code
4. Tester GitHub
   - Faire un compte (si nécessaire)
   - y publier votre projet SuperPile
   - créer un readme
   - créer un wiki et documenter le projet

#################################################################

Réaliser une classe SuperPile qui travaille avec des entiers et propose les opérations suivantes :
   - Empiler(int): Ajoute un entier qui vient se mettre au sommet de la Pile
   - Depiler(): renvoie l'entier au sommet de la Pile, et le retire de la Pile
   - Sommet(): renvoie l'entier au sommet de la Pile (ne modifie pas la Pile)
   - SousSommet(): renvoie l'entier qui se trouve une case en dessous du sommet (ne modifie pas la Pile)

Il faut une interface en français comme décrite ci-dessus (bien mieux que ces "pop()" "push()" "top()", …)
Il faut que la SuperPile soit unique et qu'il ne soit pas possible d'en instancier plus d'une
L’instance de SuperPile doit pouvoir émettre un signal quand on Depile le dernier élément. Pour cela, il faut le rendre Observable