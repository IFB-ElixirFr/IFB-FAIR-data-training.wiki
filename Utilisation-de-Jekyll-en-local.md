Cette page a pour objectif de vous expliquer comment visualiser en local le site web avant de mettre en ligne sur GitHub.

**Note** : Il est possible que vous soyez obligé d'utiliser `sudo`avant les commandes suivantes pour donner les droits d'écriture. 

## Installer Ruby Gems 

Pour installer Jekyll, vous trouverez la documentation ici : [https://jekyllrb.com/docs/installation/](https://jekyllrb.com/docs/installation/).

## Import du projet GitHub

Dans un terminal 

``` bash 
cd DOSIER_DE_TRAVAIL
git clone https://github.com/IFB-ElixirFr/IFB-FAIR-data-training.git
cd IFB-FAIR-data-training
```

## Installation jekyll et bundler gems
``` bash
gem install jekyll bundler
```

## Installer les gems 

```bash 
bundle install 
```

## Lancer le site web 

La commande suivante recharge automatiquement votre site en cas de modifications

```bash
bundle exec jekyll serve --livereload
```

## Ouvrir un navigateur web

Il ne reste plus qu'à ouvrir votre navigateur web et vous rendre à l'adresse suivante : [http://127.0.0.1:4000/IFB-FAIR-data-training/](http://127.0.0.1:4000/IFB-FAIR-data-training/) ou [http://localhost:4000/IFB-FAIR-data-training/](http://localhost:4000/IFB-FAIR-data-training/). 

## Ressources 

Pour en savoir plus sur Jekyll, nous vous proposons les ressources suivantes :
- [Documentation pour se lancer](https://jekyllrb.com/docs/step-by-step/02-liquid/)
- [https://shopify.github.io/liquid/basics/introduction/](https://shopify.github.io/liquid/basics/introduction/)
- [https://idratherbewriting.com/documentation-theme-jekyll/index.html](https://idratherbewriting.com/documentation-theme-jekyll/index.html)