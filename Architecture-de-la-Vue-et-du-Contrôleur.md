_Il est nécessaire d'avoir lu la page sur [l'architecture du Model](https://github.com/JohanBrunet/Polytheque/wiki/Architecture-du-Model) !_

_En lisant ce qui suit, lisez le code dont il est question ! Ca vous aidera pour comprendre et n'hésitez pas à vous baser sur ça pour réaliser votre propres trucs !_

## Architecture MVC : liste de jeux

Le projet met en oeuvre ce qu'on nomme un MVC. MVC est l'acronyme d'un design pattern (patron de conception) utilisé dans la quasi-totalité des applications (quelles soient Web, mobile, bureautique) et dans n'importe quel langage. Cela signifie Model-View-Controller. Ainsi le code de l'application est décomposé en 3 grosses parties : 
- **Le Model** : chargé de tout l'aspect métier (algo, prise de décision), de la représentation des données et de l'utilisation de la base de données. (Pour notre appli, ça sera les DAOs, les Services, les POJOS + les Tests sur les services)
- **La View** : c'est l'interface graphique, chargée d'afficher des choses à l'écran et de capter les actions de l'utilisateur : il n'y a aucune intelligence dans cette partie. (C'est les fichiers dont l'extension est ".fxml")
- **Le Controller** : c'est ce qui fait office de liaison entre la View et le Model : une action de l'utilisateur sur la View va être transmise au Controller associé, qui lui va décider d'utiliser certains services fournis par le Model et de reporter les modifications dans la View. (La classe MainApplication et les classes terminant par Controller, il y a un controller pour chaque fichier fxml).

Il est important de noter qu'une architecture MVC n'est jamais la même d'un projet à un autre, il faut toujours l'adapter en fonction du contexte d'utilisation.

## La View

Dans notre projet, l'interface graphique est gérée par la bibliothèque graphique JavaFX (nativement intégrée aux versions de Java JDK 1.7 et 1.8). Elle donne l'avantage de fournir beaucoup de composants graphiques et l'utilisation de fichiers XML orienté JavaFX (extension .fxml) pour définir chaque vue. Les fichiers XML sont créer grâce au plug-in "e(fx)clipse" et peuvent être éditer graphiquement avec le plug-in "Scene Builder". Ces deux plug-ins sont disponibles pour eclipse, voici la démarche à suivre : 

### E(fx)clipse

C'est un plug-in pour eclipse permettant de gérer facilement une interface graphique pour un projet Java. Pour l'ajouter, allez dans le menu "Help" d'eclipse, puis "Eclipse Market Place". Après le chargement (possiblement long), cherchez "e(fx)clipse" et installez-le, puis redemarrez. Ainsi, vous pourrez créer des fichier .fxml en faisant clic-droit sur l'arborescence du projet, puis New > Other... > JavaFX > New FXML Document.

### JavaFX Scene Builder

Cela permet d'éditer graphiquement un fichier .fxml dans une interface dédiée. C'est un plug-in qui s'ajoute à Eclipse (donc à installer sur chacun de vos ordis de développement) depuis [ici](http://www.oracle.com/technetwork/java/javafxscenebuilder-1x-archive-2199384.html). Il faut choisir la version 2.0, celle qui est tout en bas en fonction de votre système d'exploitation. Redémarrez eclipse après l'installation : vous devriez avoir l'option "Open with Scene Builder" en faisant clic-droit sur un fichier .fxml dans eclipse.

### Description de l'architecture de la View

Pour chaque écran affiché à l'utilisateur, il existe un fichier ".fxml". La fenêtre principale (qui encapsule les onglets avec tout leur contenu) est géré par "MainView.fxml", situé dans src > view. Par exemple, l'interface pour lister les jeux de la ludothèque (première interface dans l'onglet Catalogue) est gérée par le fichier "GameListView.fxml" situé dans src > view > catalog.

Comme dit précédemment, vous pouvez modifier chacun de ces fichiers soit directement en XML en double-cliquant dessus, soit avec l'éditeur graphique avec clic-droit puis "Open un Scene Builder". Cet outil est décomposé en 3 parties : 
- A gauche la bibliothèque d'éléments disponible (en haut) et la hiérarchie des composants déjà ajoutés à la vue (en bas)
- Au centre la vue, sur laquelle vous pouvez ajouter, sélectionner, déplacer et supprimer des composants.
- A droite les propriétés de chaque composant (grouper en 3 onglets)

Attention à bien sauvegarder le fichier après des modifications (CTRL + S), puis à sélectionner la racine du projet (LudoTech) dans eclipse, puis faire F5 pour le rafraîchir (et prendre en compte les modifs faites dans le Scene Builder). Au passage, si vous voulez avoir un aperçu de votre travail (sans comportement), faites un CTRL + P.

## Le Controller

Avoir une interface graphique, c'est bien, mais faudrait encore pouvoir l'utiliser. C'est le but du contrôleur : faire l'interface avec la View et le Model. Chaque vue (chaque fichier .fxml) est rattaché à un contrôleur spécifique. Par exemple, la vue "GameListView.fxml" est rattachée au contrôleur "GameListController.java".

Il existe un contrôleur principal qu'il est en réalité le lanceur de l'application (nommé "MainApplication"). Son but est simplement d'initialiser l'interface graphique avec les vues par défaut.

### Les classes de type "XXXController"

Une classe contrôleur a toujours 4 choses (exemples pris dans "GameListView.fxml"): 
- Des attributs qui sont en réalité des composants de la vue (comme "@FXML private TableView<ObservableGame> gameTable;")
- Un ou plusieurs attributs référençant des services spécifiques (comme "private GameServices gameServices")
- Une fonction d'initialisation de la vue appelée automatiquement ("private void initialize()") et qui va donner des valeurs à chaque attribut lié à un composant de la vue
- Des fonctions permettant d'effectuer des actions, comme "loadData()" qui va charger tous les jeux de la base de données dans le tableau associé)

### Les classes de type "ObservableXXX"

Une classe relativement simple qui est en réalité qu'un emballage du classe POJO. En effet, nous souhaitons séparer la partie métier (le Model) de la partie graphique (la View et le Controller). Toutefois, JavaFX a besoin que certaines choses utilisés dans les controllers soient présents dans les classes métiers (comme des attributs de type "StringProperty" utilisés uniquement par JavaFX). Pour éviter cela, nous encapsulant dont chaque classe POJO dans une classe Observable. Ainsi, toujours dans l'exemple de la liste de jeux, il existe dans le Model la classe POJO nommée Game, et dans le Controller une classe nommée ObservableGame, ayant comme attribut la référence d'un jeu de classe Game.

Regardez la fonction "initialize" de la classe "GameListController" : chaque ligne créée une nouvelle instance de PropertyValueFactory avec un nom ("id", "name", "category", etc...). Ces noms ne sont pas dans la classe Game, mais dans la classe ObservableGame sous la forme de fonctions nommées "idProperty()", "nameProperty()", etc... Chacun de ces fonctions va simplement utilisée l'attribut "Game" de la classe pour retourner les valeurs désirées comme si on utilisait directement Game. Cela permet également de construire de nouvelles valeurs, comme avec le cas de l'age recommandé. Dans Game, il existe un attribut pour l'age minimale (minimumAge) et on pour le maximale (maximumAge), sauf que dans le tableau on veut les mettre dans une seule colonne. Ainsi, la fonction "ageProperty()" de ObservableGame va simplement récupérer ces deux valeurs depuis l'attribut "Game" et les concaténer avec un trait d'union pour retourner la nouvelle valeur.

### Liaison entre Controller et View

Comme vous avez pu le voir, il y a des attributs dans GameListController qui font référence à des composants graphiques de la vue GameListView (un table, des colonnes). Pour faire ce lien, il faut ouvrir la vue dans Scene Builder, puis dans la panneau à gauche vous pouvez voir sous la hiérarchie un onglet "Controller", ouvrez le.

Dedans sont définis le contrôleur à utiliser et les attributs communs à la vue et au contrôleur. Dans le champ contrôleur, mettez simplement le chemin des packages vers votre contrôleur, comme "controller.catalog.GameListController" pour le contrôleur GameListController situé dans le package "Catalog" (car la vue GameListView est dans l'onglet Catalogue). Si on avait été dans un autre onglet, le nom du package (ici "catalog" aurait changé.

Pour la liaison avec les attributs du contrôleur, il faut cliquer sur le composant désiré (par exemple la table ou une colonne spécifique de la table), ouvrir l'onglet "Code" à droite de l'écran (le 3ème), puis écrire dans le champ nommé "fx:id" le nom exacte de l'attribut présent dans la classe contrôleur. (Par exemple "nameColumn"). 

Oubliez pas d'enregistrer la vue dans Scene Builder, puis rafraichir le projet dans Eclipse !