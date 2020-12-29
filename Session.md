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

## Insertion des cours 

Les cours ayant le même `numeroSession` seront ajouter dans l'ordre du numéro de `numeroCours`(ces informations doivent être présentes dans l'en-tête des fichiers de cours).

``` Jekyll 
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



