## Localisation : `_formateurs`

Chaque formateur est associer à une fiche. Chaque fiche formateur se trouve dans le dossier `_formateurs`. Pour créer un nouveau formateur, vous devez ajouter un fichier au format markdown (`.markdown` ou `.md`). Le nom du fichier n'a pas d'importance mais nous vous conseillons le même que celui que vous utiliserez pour le nom court (voir ci-dessous). 

## Partie YAML 

Chacune des informations sont exploitables par le site. Les informations sous l'espace ne sont pas obligatoire (githubID, ORCID, ...) mais enrichissent l'expérience. Si vous renseignez un `githubID`, le site utilisera automatiquement la photo du profil GitHub. Sinon, vous pouvez ajouter `urlImage:` suivi de l'adresse de la photo comme par exemple `urlImage: https://snappygoat.com/b/0fd18d9de6c1eaefbbd2375bb374719dc44a11fd`. 

``` Markdown
---
shortName: martinDupond
firstName: Martin 
lastName: Dupond
position: "Formateur"
localisation: "Paris"

githubID: martinDupond
ORCID: 0000-0000-0000-0000
webSite: http://martin.dupond.siteWeb.fr/
twitterID: martinDupond
linkedinID: martinDupond
mail: martin.dupond@mail.fr
---
```

:warning: Le `shortName` est comme un identifiant unique. Si vous souhaitez connecter des cours et des TPs avec les formateurs, il faudra utiliser ce `shortName`. nous conseillons d'écrire le prénom en minuscule suivi sans espace du nom débutant pas une majuscule. Nous recommandons de ne pas mettre d'accentuation ni des caractères spéciaux. 

## Partie markdown

Une brève description du formateur

``` Markdown
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus arcu augue, euismod ultricies ultricies ut, tempor nec diam. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Mauris sodales et nunc pharetra elementum. Aenean ullamcorper aliquet erat vel mattis. Nullam sed ante vel ante porttitor auctor. Sed facilisis ante nec nunc euismod, ut convallis enim ornare. Proin vel malesuada mauris. Ut egestas lectus a consequat iaculis. In nec eros lobortis, cursus turpis scelerisque, tristique arcu. Proin orci sapien, sollicitudin viverra tellus eget, mollis cursus neque. Nulla pretium eget est vitae mollis. Vivamus tempus et erat eget luctus. Quisque pulvinar urna magna, non vehicula neque ultrices sit amet. Donec ac est sit amet ligula laoreet laoreet in sed nisi.
```

## Exemple complet

``` Markdown
---
shortName: martinDupond
firstName: Martin 
lastName: Dupond
position: "Formateur"
localisation: "Paris"

githubID: martinDupond
ORCID: 0000-0000-0000-0000
webSite: http://martin.dupond.siteWeb.fr/
twitterID: martinDupond
linkedinID: martinDupond
mail: martin.dupond@mail.fr
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus arcu augue, euismod ultricies ultricies ut, tempor nec diam. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Mauris sodales et nunc pharetra elementum. Aenean ullamcorper aliquet erat vel mattis. Nullam sed ante vel ante porttitor auctor. Sed facilisis ante nec nunc euismod, ut convallis enim ornare. Proin vel malesuada mauris. Ut egestas lectus a consequat iaculis. In nec eros lobortis, cursus turpis scelerisque, tristique arcu. Proin orci sapien, sollicitudin viverra tellus eget, mollis cursus neque. Nulla pretium eget est vitae mollis. Vivamus tempus et erat eget luctus. Quisque pulvinar urna magna, non vehicula neque ultrices sit amet. Donec ac est sit amet ligula laoreet laoreet in sed nisi.
```