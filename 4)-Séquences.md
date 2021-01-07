## Localisation : `_sequences`

Les séquences est un nom générique pour désigner les cours, les TPs, les cours-TP. Elles sont stockées dans le dossier `_séquences`. Vous pouvez ajouter un cours dans ce dossier au format markdown (`.mardown` ou `.md`). Le nom du fichier n'a pas d'importance mais nous vous conseillons de les nommer ainsi : `moduleXXX_sequenceXXX.md` en remplaçant respectivement les XXX par le numéro du module où cette séquence sera donné et le numéro de la séquence dans ce module.

## Partie YAML 

Indications supplémentaires: 

- `type` peut prendre 3 choix traiter automatiquement : cours, tp ou autre. 
- `temps`: Il en faut pas oublier de mettre l'unité. 
- `formateur` : liste des `shortName` des formateurs. Ainsi, la séquence sera automatiquement ajouter à la liste des séquences du formateur (comme par exemple martinDupond ci-dessous). Il est possible de mettre directement Prénom Nom mais dans ce cas, il n'y aura pas d'association automatique avec la fiche du formateur (comme par exemple pour John Doe). 

``` Markdown 
---
title: "Titre de la séquence"
numeroSequence: 1
numeroModule: 1
type: "cours"
description: "L'objectif de ce cours est de faire connaissance"
temps: 45 minutes

formateurs :  
 - martinDupond
 - John Doe
---
```

## Partie markdown

Le contenu de la séquence. Il est possible de faire des inclusions spéciale dans cette zone (comme par exemple une image dans le répertoire de travail).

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