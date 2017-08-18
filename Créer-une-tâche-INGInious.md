Pour vous simplifiez la vie le dossier Template est à votre disposition. Il contient un caneva nommé {exercice} ainsi qu'un exemple réel de code. Toute donnée entre accolade doit être remplacée selon les critères décrits ci-bas.
 
La structure d’une tâche est la suivante:
 
    {nomTache}
    |  student
    |  | {exercice}.java
    |  | {exercice}Corr.java
    |  | {exercice}Vide.java
    |  run
    |  task.yaml
    |  config.json

        /!\ La structure minimale décrite ci-dessus doit absolument être respectée 
        sous peine d’être refusée par les tests automatiques.
 
* en cas de qcm, seul le document task.yaml doit être présent. Un dossier "public" contenant des images à ajouter dans l'exercice peut éventuellement être rajouté.

{nomTache} doit obligatoirement suivre le format **M{XX}Q{YY}_{Name}** avec:
* {XX}, le numéro de la mission auquel se rapporte la tâche INGInious. [La liste des sujets des missions est reprise ci-dessous](#sujet-des-missions).

        /!\ Bien mettre deux chiffres pour {XX},{YY} par exemple: 01 et non 1

* {YY}, le numéro de la question.
 
* {Name}, le nom de la tâche. Il commence par une majuscule et suit la notation [camelcase](https://fr.wikipedia.org/wiki/Camel_case).

# Le dossier student

Le __dossier student__ contient les fichiers suivants:
 
* {exercice}.java, la suite de test à appliquer au code de l’étudiant.

    >Vous pouvez reprendre la méthode main() générique, déjà utilisée pour les tests déjà présents et rajouter vos tests dans le fichier avec la balise @Test de JUnit pour qu’ils soient exécutés par la méthode.
 
* {exercice}Corr.java, une réponse possible à la mission. Ne négligez pas ce fichier, il sera testé et pourrait être responsable d'un refus de votre tâche.
 
* {exercice}Vide.java, le fichier dans lequel sera insérée la soumission de l’étudiant. Voici un exemple de ce type de fichier:
 
    ```javascript
    public class M01Q07Stu {
       // Code a verifier
       public static int sumFirstEvenIntegers(int n){
            int sum = 0;
            @@q1@@
           return sum;
        }
    }
    ```
    >Le code écrit par l'étudiant remplacera "@@q1@@".
 
{exercice} doit suivre le format **M{XX}Q{YY}**. C'est donc le même nom que {nomTache} avec la partie **_{Name}** en moins.

# Le fichier run 
Il permet de lancer la suite de test et les différents scripts. C’est dans ce script que vous trouverez la documentation sur les différents fichiers à avoir. 

        /!\ __Ne pas changer__ (sauf raison motivée)
 
# Le fichier task.yaml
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

## Ajouter des images dans une tâche
Il est possible d'afficher une ou plusieurs images dans l'énoncé d'une question inginious. Pour ce faire, vous pouvez ajouter un dossier "public" dans l'arborescence du dossier de votre tâche, il contiendra les images que vous désirez afficher.

Le dossier ressemblera à ceci:

    {nomTache}
    |  public
    |  | {nom_image1}.png
    |  | {nom_image2}.png
    |  student
    |  | {exercice}.java
    |  | {exercice}Corr.java
    |  | {exercice}Vide.java
    |  run
    |  task.yaml
    |  config.json


        >Conseil: optez pour un nom décrivant en quelques mots le contenu de l'image et 
suivez la convention camel case dans son écriture.

Il ne reste plus qu'à modifier le fichier "task.yaml". Insérez le bloc de code suivant dans votre description, sous la balise "context", à l'endroit où vous désirez afficher votre image:

     .. image:: {nom_de_la_tâche}/{nom_image}.png
        :height: {hauteur_de_l'image_en_pixel}px
        :width: {largeur_de_l'image_en_pixel}px
        :scale: {facteur_d'échelle}%


# Le fichier config.json
Il contient les infos utiles à la compilation.

* “customscript” : un script qui est exécuté pour faire une vérification spécifique sur le code (p.e vérifier l’utilisation de Math.pow)
*  “execcustom”: vaut 0 si il n’y a pas de script custom à exécuter
*  “nexercice”: le nombre d’exercices à faire dans la tâche
*  “corr”: vaut 0 lorsqu’il n’y a pas de fichier de correction à compiler. Pour que votre tâche passe les tests automatique, ce champs devra être mis à 1.
*  “exercice” : Nom de l’exercice. C’est lui qui est utilisé pour la nomenclature des fichiers Java

>Pour plus d'informations sur la conception des tâches, vous pouvez consulter la [documentation officielle](http://inginious.readthedocs.io/en/v0.4/teacher_doc/create_task.html)

# Annexes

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

(12. Révisions)