:construction: En construction :construction:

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

