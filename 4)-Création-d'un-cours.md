Les cours sont stockés dans le dossier `_cours`. Vous pouvez ajouter un cours dans ce dossier au format markdown (`.mardown` ou `.md`). Le nom du fichier n'a pas d'importance mais nous vous conseillons de les nommer ainsi : `sessionXXX_coursXXX.md` en remplaçant respectivement les XXX par le numéro de la session où se cours sera donné et le numéro du cours au cours de cette session. 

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
 
## Titre 

Proin porttitor, orci nec nonummy molestie, enim est eleifend mi, non fermentum diam nisl sit amet erat. Duis semper. Duis arcu massa, scelerisque vitae, consequat in, pretium a, enim. Pellentesque congue. Ut in risus volutpat libero pharetra tempor. Cras vestibulum bibendum augue. Praesent egestas leo in pede.

## Titre 

Praesent blandit odio eu enim. Pellentesque sed dui ut augue blandit sodales. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Aliquam nibh. Mauris ac mauris sed pede pellentesque fermentum. Maecenas adipiscing ante non diam sodales hendrerit.

```

**Note** : Vous pouvez voir que les formateurs ne sont pas nommés de la même façon. `martinDupond` correspond au `shortName` de Martin Dupond dont nous avons vu la fiche dans un chapitre précédent. `John Doe` n'est pas un `shortName`. Son nom sera affiché mais ne sera pas connecter à son profil de formateur.
