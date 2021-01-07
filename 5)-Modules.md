## Localisation : `_modules`

L'objectif des modules est d'organiser et regrouper des séquences. Aucun contenu pédagogique n'est directement écrit dans une page de module. Si vous souhaitez ajouter du contenu, il faudra créer une séquence. Les séquences seront ajoutées automatiquement dans l'ordre croissant des numéro de séquences (variable `numeroSequence` dans la partie YAML des fichiers séquence) et en fonction du leur numéro de module (variable `numeroModule` dans la partie YAML des fichiers séquence).

Les fichiers module **doivent** être enregistrés dans le dossier `_modules` et avoir comme extension `.markdown` ou `.md`. 

## Partie YAML 

Toutes les variables sous l'espaces ne sont pas obligatoires (à partir de `objectives`). Si vous les utilisez, des boites vont apparaîtront automatiquement. 

``` Markdown
---
title: Module 1
header_title: Module 1
header_subTitle: Le sous titre du module
numeroModule : 1
timeStart: "13-01-2021 09:00"
timeEnd: "13-01-2021 12:00"
timezone: "Europe/Paris"

objectifs:
    - Objectif 1
    - Objectif 2
    - Objectif 3
  
questions:
    - Question 1
    - Question 2

prerequis:
    - prerequis 1
    - prerequis 2

messages:
    - Message 1
    - Message 2
    - Message 3

homework:
    - homework 1
    - homework 2
    - homework 2

fomulaireAvis: "https://LIEN_VERS_FORMULAIRE"
---
```

**Note** : Si vous souhaitez un bouton "Ajouter au calendrier fonctionnel, le format doit être comme dans l'exemple ci-dessus.

## Partie markdown

Vous pouvez ajouter une introduction à votre Module 

``` Markdown 
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. 
 
```

## Exemple complet

``` Markdown
---
title: Module 1
header_title: Module 1
header_subTitle: Le sous titre du module
numeroModule : 1
timeStart: "13-01-2021 09:00"
timeEnd: "13-01-2021 12:00"
timezone: "Europe/Paris"

objectifs:
    - Objectif 1
    - Objectif 2
    - Objectif 3
  
questions:
    - Question 1
    - Question 2

prerequis:
    - prerequis 1
    - prerequis 2

messages:
    - Message 1
    - Message 2
    - Message 3

homework:
    - homework 1
    - homework 2
    - homework 2

fomulaireAvis: "https://LIEN_VERS_FORMULAIRE"
---
```