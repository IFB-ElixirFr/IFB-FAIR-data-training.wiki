Les fichiers que vous pouvez ajouter/modifier se divisent en deux parties

## Un en-tête en YAML

Entre les `---`, vous trouverez un ensemble de variables qui peuvent être exploitées automatiquement par le site. Certaines sont obligatoires et d'autres facultatives (à voir spécifiquement pour les fichiers `formateur`, `sequence`, `module`, `ressource` et `edition`).

**Exemple** : Extrait de la séquence "Brise glace"

``` Markdown
---
title: "Activité Brise Glace"
numeroSequence: 1
numeroModule: 1
type: "cours"
description: "L'objectif de ce cours est de faire connaissance"
temps: 45 minutes

formateurs : 
 - fredericdeLamotte
 - gauthierSarah
 - heleneChiapello
 - jeanfrancoisDufayard
 - julienSeiler
 - lionelMaurel
 - pauletteLieby
 - thomasdenecker

---
```

## Un corps en markdown

Dans cette partie, vous écrirez le contenu de la page en markdown comme une description d'un formateur, votre cours, une introduction à votre module, ....

**Exemple** : Extrait de la séquence "Brise glace"

``` Markdown
---
title: "Activité Brise Glace"
numeroSequence: 1
numeroModule: 1
type: "cours"
description: "L'objectif de ce cours est de faire connaissance"
temps: 45 minutes

formateurs : 
 - fredericdeLamotte
 - gauthierSarah
 - heleneChiapello
 - jeanfrancoisDufayard
 - julienSeiler
 - lionelMaurel
 - pauletteLieby
 - thomasdenecker

---
Bienvenue à toutes et à tous dans la formation FAIR Data proposée par l'IFB. Nous sommes ravis de vous accueillir !
```

## Exemple complet 

**Exemple** : Extrait de la séquence "Brise glace"

``` Markdown
---
title: "Activité Brise Glace"
numeroSequence: 1
numeroModule: 1
type: "cours"
description: "L'objectif de ce cours est de faire connaissance"
temps: 45 minutes

formateurs : 
 - fredericdeLamotte
 - gauthierSarah
 - heleneChiapello
 - jeanfrancoisDufayard
 - julienSeiler
 - lionelMaurel
 - pauletteLieby
 - thomasdenecker

---
Bienvenue à toutes et à tous dans la formation FAIR Data proposée par l'IFB. Nous sommes ravis de vous accueillir !
```


