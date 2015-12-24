# Installation de l'environnement de développement

Pour développer sur Polytheque, il faut : 
* Avoir la version 1.7 pour le développement (JDK 7) de Java (http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
* Installer Eclipse
* Paramétrer la connexion à la base de données

## Eclipse (Mars)

### Téléchargement
* Allez sur le site d'Eclipse : https://eclipse.org/downloads/
* Cliquez sur la version de l'installer (en haut, ne pas prendre les packages) que vous préférez (32/64 bits)
* Lancez ce que vous venez de télécharger (Eclipse Installer)
* Une liste des packages disponibles apparaît : cliquez sur "Eclipse IDE for Java Developers"
* Choisissez où l'installer et les raccourcis (vous pouvez l'installer n'importe où), puis cliquez sur "Install"
* Lancez Eclipse

### Paramétrage
* Laissez le workspace par défaut (ou choisissez en un vide)
* Cliquez sur la flèche en haut à droite "Workbench"
* L'interface est composée d'onglets
 * Fermez les onglets Javadoc et Declaration (en bas) + Task List (à droite)
 * Glissez l'onglet Outline (à droite) à côté de l'onget Package Explorer (à gauche)
 * Ajoutez les onglets suivants (menu Window > Show View) : 
  * Console 
  * Other... > Git > Git Repositories
  * Other... > Git > Git Staging
  * Other... > Java > JUnit

### Cloner le projet depuis GitHub
* Il faut avoir créer un compte GitHub et avoir acceptez l'invitation que je vous ai envoyé
* Copiez le lien suivant : https://github.com/JohanBrunet/Polytheque.git
* Dans l'onglet Git Repositories, cliquez sur "Clone a Git repository"
* Normalement, tout est déjà renseigné, sinon : 
 * URI : https://github.com/JohanBrunet/Polytheque.git
 * Host : github.com
 * Repository path : /JohanBrunet/Polytheque.git
 * Protocol : HTTPS
 * Port : {Rien}
 * User : {Votre nom d'utilisateur GitHub, attention aux majuscules et minuscules}
 * Password : {Votre mot de passe GitHub}
 * Cocher "Store in Secure Store"
* Next, next, finish
* Une ligne est apparue dans l'onglet Git Repositories, c'est la copie locale du dépôt GitHub
* Déployez l'arborescence de "Polytheque [master] - ..." > Remotes > origin
 * Sur chaque ligne (2 au total), faites clique-droit > Change Credentials, renseignez votre nom d'utilisateur GitHub + votre mot de passe (pour ne pas avoir à le retaper à chaque fois)

### Importer le projet dans Eclipse
* Dans l'onglet Package Explorer (à gauche), faites clic-droit > Import...
* Choisissez Git > Projects from Git, puis Next
* Choisissez Existing local repository, puis Next
* Choisissez Polytheque, puis Next
* Vérifiez que "Import existing Eclipse projects" est bien coché (le premier), puis Next
* Vérifiez que "Polytheque (C:\...)" est bien coché, puis Finish
* Le projet apparaît alors dans le Package Explorer, dépliez-le pour le parcourir
 * src : le code source de l'appli
 * JRE System Library : la librairie Java utilisée (ici la 1.8)
 * Referenced Libraries : les librairies tierces (ici MySQL)
 * db : la base de données de l'application (impossible d'y accéder directement)
 * lib : le fichier source (.jar) de MySQL
* Vérifier que l'application compile en allant dans src > launcher, puis clic-droit sur Polytheque.java > Run As... > Java Application (Vous devez avoir affiché "L'application compile !" dans l'onglet Console)
* Bravo, vous avez importé le projet avec succès !