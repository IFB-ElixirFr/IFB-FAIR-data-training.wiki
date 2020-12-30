## Information générales

L'objectif des sessions est d'organiser et regrouper des cours ensembles. Aucun contenu pédagogique n'est directement écrit dans une page de session. Si vous souhaitez ajouter du contenu, il faudra créer un cours. 

Les fichiers sessions **doivent** être enregistrés dans le dossier `_sessions` et avoir comme extension `.markdown` ou `.md` (et ne pas avoir le même nom). 

## En-tête (YAML)

Entre les `---`, un ensemble d'information doivent être renseignées. Les termes ci-dessous ne doivent pas être modifiés si vous souhaitez avoir un rendu correct.

``` YAML
---
layout: session
title: 
header_title: 
header_subTitle: 
numeroSession : 

timeStart: 
timeEnd: 
timezone: 

formateurs:

objectifs:
  
questions:

messages:

homework:

---

```

Lorsque vous souhaitez ajouter un liste à un des arguments, il suffit de les séparer par des retours chariot et des tirets comme dans l'exemple ci-dessous :

``` YAML
---
layout: session
title: Session 1
header_title: Session 1
header_subTitle: "Titre de la session"
numeroSession : 1

timeStart: "13-01-2021 09:00"
timeEnd: "13-01-2021 12:00"
timezone: "Europe/Paris"

formateurs:
    - John Doe
    - Martin Dupond

objectifs:
    - Objectif 1
    - Objectif 2
    - Objectif 3
  
questions:
    - Question 1 ? 
    - Question 2 ?

messages:
    - Message 1
    - Message 2
    - Message 3

homework:
    - Consigne 1
    - Consigne 2
    - Consigne 3
---

```

### Les formateurs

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

## Insertion des cours 

Les cours ayant le même `numeroSession` seront ajouter dans l'ordre du numéro de `numeroCours`(ces informations doivent être présentes dans l'en-tête des fichiers de cours).

``` jekyll 
{% assign listeCours = site.cours | where:"numeroSession", page.numeroSession | sort:"numeroCours" %}

{% for item in listeCours  %}
{% assign content = item.content %}

## {{item.title}}

{{ content }}

{% endfor %}
```

## Insertion automatique

Plusieurs zones sont générées et insérées automatiquement :
- une table des matières latérales ;
- une zone `Programme` remplie à l'aide des informations fournies dans `timeStart`, `timeEnd`, ` formateurs`, `questions` et `objectifs` de l'en-tête ;
- une zone `Take home message`, remplie à partir des `messages` de l'en-tête ;
- une zone `Homework`, remplie à partir des `homework` de l'en-tête.

## Exemple complet d'un fichier session (`session1.md`) 

``` markdown
---
layout: session
title: Session 1
header_title: Session 1
header_subTitle: "Titre de la session"
numeroSession : 1

timeStart: "13-01-2021 09:00"
timeEnd: "13-01-2021 12:00"
timezone: "Europe/Paris"

formateurs:
    - John Doe
    - Martin Dupond

objectifs:
    - Objectif 1
    - Objectif 2
    - Objectif 3
  
questions:
    - Question 1 
    - Question 2

messages:
    - Message 1
    - Message 2
    - Message 3

homework:
    - Consigne 1
    - Consigne 2
    - Consigne 3
---


{% assign listeCours = site.cours | where:"numeroSession", page.numeroSession | sort:"numeroCours" %}

{% for item in listeCours  %}
{% assign content = item.content %}

## {{item.title}}

{{ content }}

{% endfor %}
```



