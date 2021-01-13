:construction: En construction :construction:

## Via le YAML
Pour rappel, la partie en YAML est la partie en haut du fichier markdown entre `---`.

### Dans un fichier module 

**Take home messages** 

```
messages:
    - Message 1
    - Message 2
    - Message 3
```

**Des objectifs** 

```
objectifs:
    - Objectif 1
    - Objectif 2
    - Objectif 3
```

**Des Prérequis**

```
prerequis:
    - prerequis 1
    - prerequis 2
    - prerequis 3
```

## Inclure un PDF 

### Disponible dans le répo 

Le site est constituer de divers dossiers dont un dossier `assets/PDFs`. Dans ce dossier, vous pouvez ajouter votre fichier. Par exemple pour inclure le fichier `slide_test.pdf`, vous deviez copier la ligne ci-dessous :

``` 
{% capture urlPdf %} {{site.baseurl}}/assets/PDFs/slide_test.pdf {% endcapture %}
{% include pdf.html adresse=urlPdf %}
```

### Un PDF en ligne 

```
{% include pdf.html adresse="https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"%}

```
## Inclure une image 

``` markdown
![FAIR](https://upload.wikimedia.org/wikipedia/commons/thumb/a/aa/FAIR_data_principles.jpg/800px-FAIR_data_principles.jpg)
```

## Inclure une zone `Question`

## Inclure une zone `Take home message`

