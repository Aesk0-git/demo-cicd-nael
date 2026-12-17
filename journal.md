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


## TP 08
### Etape 1.1 :
1er test :

    @Test
    @DisplayName("parse reads MAJOR.MINOR.PATCH")
    void parse_reads_the_three_numbers() {
        Version version = Version.parse("1.4.2");   --> éxécuté
    
        assertEquals(1, version.major());   --> vérifié
        assertEquals(4, version.minor());   --> vérifié
        assertEquals(2, version.patch());   --> vérifié
    }

2eme test :

    @Test
    @DisplayName("a feature resets the patch")
    void next_minor_resets_the_patch() {
    Version next = Version.parse("1.4.2").nextMinor();  --> éxécuté
    
        assertEquals("1.5.0", next.toString()); --> vérifié
    }

3eme test :

    @Test
    @DisplayName("versions compare number by number, not as text")
    void compare_is_numeric() {
        assertTrue(Version.parse("1.10.0").compareTo(Version.parse("1.9.0")) > 0);  --> vérifié & éxécuté
    }


4eme test :

    @Test
    @DisplayName("a malformed version is rejected, never guessed")
    void parse_rejects_garbage() {
        assertThrows(IllegalArgumentException.class, () -> Version.parse("1.4"));   --> vérifié & éxécuté
    }


### Etape 2.3 :
Rouge : j'ai bien eu le rouge avec l'erreur cannot find symbol

### Etape 2.4 :
Vert : C'est bon je passe bien au vert car j'ai le BUILD SUCCESS à la fin du test !

### Etape 2.5 :
Refactor : j'ai fait une méthode qui permet de changer les versions

### Etape 2.6 :
test limites : j'ai bien les deux test qui fonctionne car aucune erreur lors du lancement du test (BUILD SUCCESS)

le 1er test parse pour la version 0.0.0

le 2e test compare la version 2.0.0 et la 1.99.99 et permet de verifier que le major passe avant le minor et le patch


### Etape 3.7 :
Prediction :

Je pense que ca ne va pas fonctionner car on ne test pas toutes les methodes qui sont dans Version.java (comme increment, nextpatch, ...)

confirmation de la prediction : [WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.75, but expected minimum is 0.80

On est à 75% de couverture ce qui n'est donc pas suffisant. En ajoutant 3 tests (nextPatch, catch de parse et patch de compareTo) on est passé à 96% de couverture !

### Etape 4.12 :
    [ERROR] High: Comparison of String objects using == or != in org.sebsy.cicd.Version.isZero() [org.sebsy.cicd.Version] At Version.java:[line 78] ES_COMPARING_STRINGS_WITH_EQ

    https://github.com/Aesk0-git/demo-cicd-nael/actions/runs/50101463760/job/154473938052?pr=1

Diagnostic : Spotbugs est pas content car on compare deux String avec le == au lieu de .equals()

### Etape 4.13 :
le verify a bien fonctionné (BUILD SUCCESS)

### Etape 6.18 :
    [WARNING] Rule violated for class org.sebsy.cicd.Version: instructions covered ratio is 0.60, but expected minimum is 0.

sur la PR on voit bien :

all checks have failed, 2 failing checks, CI / build (21) (pull_request), CI / build (25) (pull_request), et le bouton Merge pull request ets bien grisé et non cliquable.

