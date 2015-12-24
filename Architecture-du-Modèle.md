Pour réaliser les fonctionnalités métiers de l'application (gérer les membres, les jeux, les prêts...) il faut travailler dans le package "model". L’architecture de ce dernier est standardisée afin : 
- d'assurer une certaine robustesse au code
- d'avoir une modularité et un découpage net des fonctionnalités
- de permettre aux développeurs de s'y retrouver facilement
- de tester toutes les fonctionnalités
- de rendre simple l'ajout d'une interface graphique

Ainsi, pour chaque classe métier (Jeu, Adherent, ...) nommée ici "Class", nous avons l'architecture suivante : 

![](http://img11.hostingpics.net/pics/662351ModleArchi.png)

- Les classes **DAO** et **Tests** (en gris) sont celles déjà écrites, utilisées par toutes les autres classes (vous ne devez donc pas les écrire). 

- **Class** représente la classe métier utilisée, celle reprenant la structure de la table associée : ses attributs sont les colonnes de la table, elle a un constructeur et des fonctions "get" et "set" pour chaque attribut. Celle classe n'a aucune intelligence, elle sert juste de conteneur. Cela s'appelle un POJO (pour Plain Old Java Object). Les 3 autres classes (**ClassDAO**, **ClassServices**, **ClassTests**) manipulent des objets de type **Class**, d'où les flèches en pointillés.

- **ClassDAO** représente la classe d'accès à la base de données et dispose des 4 fonctions : "create", "retreive", update", "delete" (CRUD). Elle étend la classe **DAO** (symbolisé par la flèche blanche) grâce à "extends DAO".

- **ClassServices** représente la classe exposant les fonctionnalités réalisables sur les objets de type **Class**. Les fonctions écrites dedans sont les seules à pouvoir utiliser les fonctions de **ClassDAO** (d'où la flèche noire de **ClassServices** vers **ClassDAO**). Les fonctionnalités de base ressemblent à celles de **ClassDAO**, mais d'autres seront ajoutées avec le temps. Les fonctions listées ici seront utilisées par l'interface graphique.

- **ClassTests** représente les tests effectués sur le type de données Class : il s'agit de tests unitaires. Il est nécessaire que cette classe étende la classe Tests afin d'amorcer correctement le test (via "extends Tests"). Chaque fonctions de **ClassServices** doit faire l'objet d'au moins une fonction de test dans **ClassTests** (le but étant de couvrir tous les cas possibles). 

*Inspirez-vous de l'architecture et du code réalisés pour la classe Jeu ! (Jeu, JeuDAO, JeuServices, JeuTests)*