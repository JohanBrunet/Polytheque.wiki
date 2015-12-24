# Récupérer des modifications depuis GitHub (Pull a commit)

/!\ Il est nécessaire d'avoir déjà cloné le projet dans son Eclipse (voir wiki sur l'installation) !

Il suffit de faire un clic-droit sur le projet Polytheque dans le Package Explorer, puis aller dans Team > Pull. Vous récupérez alors les dernières modifications effectuées par les autres développeurs. 

Il peut y avoir des conflits entre ce que vous avez modifié et les modifs que vous voulez télécharger (modification de la même ligne par exemple, mais ça reste rare). Dans ce cas là, les zones conflictuelles apparaîtrons entre chevrons sous la forme : 

![](http://fr.gitready.com/images/conflicts.png)

Le première partie (celle dans les chevrons en haut) est celle issue de GitHub, la seconde partie (celle dans les chevrons du bas, après la ligne séparatrice) est celle correspondant à vos propres modifications.
Pour corriger, garder la portion de code que vous jugez correcte (en enlevant les chevrons et le code qui vous ne souhaitez pas) ou réécrivez cette partie en prenant en compte à la fois vos modifs et celles de l'autre développeur. Si vous n'êtes pas sûr de vous, voyez avec l'auteur de ce commit (celui qui a envoyé les modifications).

# Envoyer des modifications vers GitHub (commit)

/!\ Toujours faire un "pull" dans Eclipse sur le projet Polytheque avant de faire un commit (détaillé dans la partie précédente)

Lorsque vous modifiez des fichiers et les sauvegardez, le symbole chevron fermant (">") apparaît à gauche du nom du fichier/package, dans l'onglet Package Explorer. Cela signifie que vos modifications sur ce fichier/package n'ont pas encore été envoyées à GitHub.

![](http://img15.hostingpics.net/pics/198588Packageviewermodif.png)

Allez dans l'onglet Git Staging (référez vous au wiki de l'installation s'il n'est pas ouvert). Veillez à bien avoir cliquez sur le nom du projet dans l'onglet Git Repositories et d'avoir activé la synchronisation en sélectionnant la flèche double sens tout en haut à droite de l'onglet. Vous pouvez cliquer sur la double flèche en rotation pour mettre à jour l'interface (mettre à jour la liste des fichiers à envoyer par exemple).

Si vous avez fait des modifications, des fichiers sont apparus dans la boite Unstaged Changes. Pour dire que vous souhaitez les envoyer à GitHub, déplacez-les dans la seconde boite Staged Changes. Vous n'êtes pas obligés de tous les envoyer, mais faites attention à ce que les fichiers envoyés ne nécessitent pas les modifications opérées dans les fichiers non envoyés. Vous pouvez cliquer sur un des fichiers, puis faire CTRL+A pour tous les sélectionner et les glisser ensemble dans la seconde boite (c'est plus rapide).

Concernant la boite Commit Message : il est absolument nécessaire de respecter le modèle ci-dessous, c'est à dire renseigner le numéro de l'histoire (de l'issue dans GitHub) entre crochets et précédé d'un "#". Ce numéro est visible après le titre quand vous affichez une histoire sur le site de GitHub. Faites suivre le numéro de l'histoire par le nom de l'histoire. Enfin, listez ce que vous avez fait d'important dans vos modifications : ne dites pas lignes par lignes, mais en gros, juste à titre indicatif. (Le détail des ajouts/suppressions lignes par lignes est déjà prit en charge par GitHub). Cliquez enfin sur "Commit & Push". Voici un exemple de commit : 

![](http://img15.hostingpics.net/pics/366913Commit.png)

*Si vous avez des problèmes sur l'utilisation de GitHub dans Eclipse, merci de m'en faire part rapidement. En effet, on peut faire facilement des bêtises sur un système de versioning (ici Git) et c'est plutôt long à réparer ! :)*