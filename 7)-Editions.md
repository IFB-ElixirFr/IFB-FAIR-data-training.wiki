## Localisation : `_editions`

L'objectif des éditions est de regrouper les modules réalisés lors de l'éditions et toutes les infroamtions spécifiques à l'édition (localisation, ...) ainsi que toutes les créations lors de cette édition. 

Les fichiers édition **doivent** être enregistrés dans le dossier `_editions` et avoir comme extension `.markdown` ou `.md`. 

## Partie YAML 

``` Markdown
---
title: "Titre de l'édition"
description: "Description de l'édition"
numeroEdition : 1

timeStart: "13-01-2021 09:00"
timeEnd: "21-01-2021 12:00"
timezone: "Europe/Paris"
---
```

## Partie markdown

Pour ajouter du contenu spécifique à l'édition. 

``` Markdown 
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. 
```

## Exemple complet
``` Markdown
---
title: "Titre de l'édition"
description: "Description de l'édition"
numeroEdition : 1

timeStart: "13-01-2021 09:00"
timeEnd: "21-01-2021 12:00"
timezone: "Europe/Paris"
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed non risus. Suspendisse lectus tortor, dignissim sit amet, adipiscing nec, ultricies sed, dolor. Cras elementum ultrices diam. Maecenas ligula massa, varius a, semper congue, euismod non, mi. 
```