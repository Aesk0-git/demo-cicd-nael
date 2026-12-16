## TP 07

### Etape 2.4 :
| Run     | Heure | Durée | Lien du run |
| ------- |-------|-------| ----------- |
| prévu   | 11:17 | 10s   | —           |
| 1er run | 11:21 | 25s   |    https://github.com/Aesk0-git/demo-cicd-nael/actions/runs/49773490418         |
| 2e run  | 11:24 | 18s   |    https://github.com/Aesk0-git/demo-cicd-nael/actions/runs/49773490418         |


### Etape 2.5 :
1er run : 

maven cache is not found

Il a installé le cache maven au premier run c'est pour ça que le 1er run a prit plus de temps

2e run : 

Cache restored successfully

Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f

Il a pu utiliser le cache maven d'installé au 1er run plutot que de l'installer. D'où le fait que le deuxieme run soit plus rapide.


### Etape 3.7 :
Prediction :

vu qu'on a modifié le pom.xml alors c'est la 25 qui devrait encore compiler et plus la 21 car c'est le pom.xml qui "guide" maven

Erreur :
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]

vu qu'on a demander à faire un programme compatible avec java 25 alors qu'on a ici une machine avec du java 21 alors forcement il ne comprend pas les nouveauté du java 25.

### Etape 4.9 :
voici le resultat du https://localhost:8080/version : {"version":"0.1.0-SNAPSHOT"} donc le /version répond bien.

### Etape 4.10 :
Prediction : Je pense que le job sera en vert car il va utiliser le chemin donné pour aller trouver le fichier, il ne va pas le trouver va faire un log comme quoi il n'a pas trouvé mais va continuer les prochaines etapes.

warning apres action :
build (25)
No files were found with the provided path: un_dossier/demo-cicd-*.jar. No artifacts will be uploaded.

Donc ma prediction etait bonne !!!