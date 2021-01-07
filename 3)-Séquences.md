## Localisation : `_sequences`

Les séquences est un nom générique pour désigner les cours, les TPs, les cours-TP. Elles sont stockées dans le dossier `_séquences`. Vous pouvez ajouter un cours dans ce dossier au format markdown (`.mardown` ou `.md`). Le nom du fichier n'a pas d'importance mais nous vous conseillons de les nommer ainsi : `moduleXXX_sequenceXXX.md` en remplaçant respectivement les XXX par le numéro du module où cette séquence sera donné et le numéro de la séquence dans ce module.

## Partie YAML 


``` Markdown 
---
title: "Titre de la séquence"
numeroSequence: 1
numeroModule: 1
numeroEdition:
    - 1
type: "cours"
description: "L'objectif de ce cours est de faire connaissance"
temps: 45 minutes

formateurs :  
 - martinDupond
 - John Doe
---
```

### Indications supplémentaires 

- `type` peut prendre 3 choix traiter automatiquement : cours, tp ou autre. 
- `temps`: Il en faut pas oublier de mettre l'unité. 
- `formateur` : 

Les formateurs peuvent être nommés de deux façons : 
- Par une chaine de caractère libre comme : `John Doe` ;
- Par le nom court renseigné dans l'en-tête du fichier du formateur (vous pouvez créer de nouveau formateur comme décrit [ici]()) ;

Par exemple, si nous regardons la ficher de John Doe (stocké dans le dossier `_formateurs` : 

``` Markdown
--- 
shortName: johnDoe
firstName: John 
lastName: Doe
position: Formateur
localisation: "France"

githubID: johnDoe
mail: john.doe@mail.com
ORCID: 0000-0000-0000-0000
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus arcu augue, euismod ultricies ultricies ut, tempor nec diam. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Mauris sodales et nunc pharetra elementum. Aenean ullamcorper aliquet erat vel mattis. Nullam sed ante vel ante porttitor auctor. Sed facilisis ante nec nunc euismod, ut convallis enim ornare. Proin vel malesuada mauris. Ut egestas lectus a consequat iaculis. In nec eros lobortis, cursus turpis scelerisque, tristique arcu. Proin orci sapien, sollicitudin viverra tellus eget, mollis cursus neque. Nulla pretium eget est vitae mollis. Vivamus tempus et erat eget luctus. Quisque pulvinar urna magna, non vehicula neque ultrices sit amet. Donec ac est sit amet ligula laoreet laoreet in sed nisi.

```

En utilisant `johnDoe`, un lien vers la page du formateur est automatiquement généré. Vous trouverez sur cette page, toutes les informations le concernant et tous les cours qu'il donne. 


## Partie markdown

Le contenu de la séquence. Il est possible de faire des inclusions spéciale dans cette zone (comme par exemple une image dans le répertoire de travail). Toutes les insertions spéciales sont décrites dans une page de ce wiki. 

``` Markdown 

## Titre 
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. 
 
{% include repoImage.html pathInRepo="assets/img/divers/WIP.png" %}

## Titre 

Proin porttitor, orci nec nonummy molestie, enim est eleifend mi, non fermentum diam nisl sit amet erat. Duis semper. Duis arcu massa, scelerisque vitae, consequat in, pretium a, enim. Pellentesque congue. Ut in risus volutpat libero pharetra tempor. Cras vestibulum bibendum augue. Praesent egestas leo in pede.

## Titre 

Praesent blandit odio eu enim. Pellentesque sed dui ut augue blandit sodales. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Aliquam nibh. Mauris ac mauris sed pede pellentesque fermentum. Maecenas adipiscing ante non diam sodales hendrerit.

```

## Exemple complet

``` Markdown 

---
title: "Titre du cours 1"
numeroCours: 1
numeroSession: 1
numeroEdition:
    - 1
description: "Une courte description du cours"
temps: 40 minutes

formateurs : 
 - martinDupond
 - John Doe
---

## Titre 
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. 

{% include repoImage.html pathInRepo="assets/img/divers/WIP.png" %}

## Titre 

Proin porttitor, orci nec nonummy molestie, enim est eleifend mi, non fermentum diam nisl sit amet erat. Duis semper. Duis arcu massa, scelerisque vitae, consequat in, pretium a, enim. Pellentesque congue. Ut in risus volutpat libero pharetra tempor. Cras vestibulum bibendum augue. Praesent egestas leo in pede.

## Titre 

Praesent blandit odio eu enim. Pellentesque sed dui ut augue blandit sodales. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Aliquam nibh. Mauris ac mauris sed pede pellentesque fermentum. Maecenas adipiscing ante non diam sodales hendrerit.

```