Ce répo reprend l'ensemble des exercices destiné aux étudiants du cours [LSFAB1401](https://uclouvain.be/cours-2017-LFSAB1401) de l'UCL et réalisable sur la plateforme INGInious.

# Installer INGInious

Ouvrez ce [lien](https://github.com/OpenWeek/vagrant-ow2017#installer-et-lancer-la-vm) et suivez les instructions
 
# Structure du repo
 
La racine du repo contient 2 sous-dossiers:
* Task, contenant les tâches INGInious validées par un administrateur.
* Template, contenant la structure d'une tâche ainsi qu’un exemple réel de code.

Lorsque une tâche est soumise via un pull-request, elle passe par une série de tests automatiques afin de vérifier qu'elle correspond bien aux [critères requis](#créer-une-tâche-inginious)

Si elle ne passe pas les tests, l'auteur de la tâche recevra un feedback

Dans le cas contraire, la tâche sera en attente de la confirmation d'un administrateur du repo git. Une fois validée, elle apparait dans le dossier Tasks.
 
# Créer une tâche INGInious
 
Pour vous simplifiez la vie le dossier Template est à votre disposition. Il contient un caneva nommé {exercice} ainsi qu'un exemple réel de code. Toute donnée entre accolade doit être remplacée selon les critères décrits ci-bas.
 
La structure d’une tâche est la suivante:
 
    M{XX}QYY_{Name}
    |  student
    |  | {exercice}.java
    |  | {exercice}Corr.java
    |  | {exercice}Vide.java
    |  run
    |  task.yaml
    |  config.json

        /!\ La structure décrite ci-dessus doit absolument être respectée 
        sous peine d’être refusée par les tests automatiques.
 
Le __nom du dossier__ contenant la tâche doit obligatoirement suivre le format M{XX}Q{YY}_{Name} avec:
* {XX}, le numéro de la mission auquel se rapporte la tâche INGInious. [La liste des sujets des missions est reprise ci-dessous](#sujet-des-missions).

        /!\ Bien mettre deux chiffres pour {XX},{YY} par exemple: 01 et non 1

* {YY}, le numéro de la question.
 
* {Name}, le nom de la tâche. Il commence par une majuscule et suit la notation [camelcase](https://fr.wikipedia.org/wiki/Camel_case).

## Le dossier student

Le __dossier student__ contient les fichiers suivants:
 
* {exercice}.java, la suite de test à appliquer au code de l’étudiant.
 
* {exercice}Corr.java, une réponse possible à la mission.
 
* {exercice}Vide.java, le fichier dans lequel sera insérée la soumission de l’étudiant. Voici un exemple de ce type de fichier:
 
    ```javascript
    public class M1Q7Stu {
       // Code a verifier
       public static int sumFirstEvenIntegers(int n){
            int sum = 0;
            @@q1@@
           return sum;
        }
    }
    ```
    Le code écrit par l'étudiant remplacera "@@q1@@".
 
## Le fichier run 
Il permet de lancer la suite de test et les différents scripts. C’est dans ce script que vous trouverez la documentation sur les différents fichiers à avoir. 

        /!\ *Ne pas changer* (sauf raison motivée)
 
## Le fichier task.yamal
Il contient toutes les infos relatives à la tâches INGInious tel que les auteurs,le nom de la tâche, les questions… 
 
Ouvrez le et suivez les instructions du début du documents.
(reprise-ci dessous)
* Écrivez votre nom derrière la balise "author"
* Écrivez le nom de la tâche entre simples guillements ( ' )  derrière la balise "name"
* Écrivez l'énoncé de l'exercice sous la balise "context". N'oubliez pas d'indenter tout votre texte par rapport à la balise.
* Sous la balise "problems", écrivez une nouvelle balise "q1" qui corresond à votre sous-question, indentée par rapport à la balise "problems"
* Sous la balise "q1", complétez les balises nécessaires ("name" correspond au titre de la sous-question, "header" à un court énoncé de celle-ci).  
* Inutile de toucher aux autres balises.
* Le texte de l'énoncé de l'exercice (sous la balise "context") est écrit en langage reStructuredText (rst) :
* "::" permet d'afficher un bloc de code. Le code doit  être séparé de "::" par une ligne vide et être indenté par rapport à "::"
* ".. code-block:: java correspond à "::" mais avec la précision qu'il doit le mettre en couleur en fonction de la syntaxe java

## Le fichier config.json
Il contient les infos utiles à la compilation.

* “customscript” : un script qui est exécuté pour faire une vérification spécifique sur le code (p.e vérifier l’utilisation de Math.pow)
*  “execcustom”: vaut 0 si il n’y a pas de script custom à exécuter
*  “nexercice”: le nombre d’exercices à faire dans la tâche
*  “corr”: vaut 0 lorsqu’il n’y a pas de fichier de correction à compiler
*  “exercice” : Nom de l’exercice. C’est lui qui est utilisé pour la nomenclature des fichiers Java
 
# Bonnes pratiques à respecter

* Pour les exercices du début du cours, récupérez toutes les exceptions et transmettez les messages dans un langage compréhensible par les étudiants.

* Le projet est Open Source, donc spécifiez bien toutes vos méthodes pour que les futurs contributeurs puissent comprendre ce que vous faites.

* Vous pouvez reprendre la méthode main() générique, déjà utilisée pour les tests déjà présents et rajouter vos tests dans le fichier avec la balise @Test de JUnit pour qu’ils soient exécutés par la méthode.

* Suivez un style de coding cohérent(indentation,nom de variable explicite...)


# Annexes

tiré du moodle du [cours 1401 de l'ucl](https://uclouvain.be/cours-2017-LFSAB1401)
## Sujet des missions:
1. Mise en route
2. Bases de programmation en Java
3. Méthodes et sous-routines
4. Chaînes de caractères
5. Tableaux
6. Classes et objets
7. Extension et héritage
8. Interfaces
9. Fichiers
10. Arraylist
11. Structures chaînées

