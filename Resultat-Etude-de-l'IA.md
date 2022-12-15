# Etude de l'IA

## Introduction

Ayant des soucis ave l'acquisition de données, je suis passé sur un jeu de données que j'ai trouvé en ligne https://www.kaggle.com/code/akshita72/hand-gesture-recognition-from-emg-signals/data dont je remercie le créateur de le laisser à disposition au public.

Le principe du jeu de donnée c'est d'avoir 64 points sur les signaux musculaires d'une personne et de détecter si la personne fait un signe:
`0 - Pierre` `1 - Ciseaux` `2 - Papier` `3 - Ok`

### Configuration

Au vu du jeu de données (de plutôt grande taille) le solver choisi est `adam`. Il est le plus adapté sur les jeu de grande taille et traite relatviement vite celle-ci.

> La configuration de l'ia est dans le fichier `data_analyse > ia_training > config.py` toutes les variables y sont stockés.
> https://github.com/Harcameur/projet-ensam/blob/main/data_analyse/ia_training/config.py

### Ratio de test

On choisi aussi pour l'entrainement la part des données utilisé en test une fois l'IA entrainé. On utilise ici 40% du jeu. Après des test ce ratio parait être le bon compromis entrainement/test.

## Optimisation

### Trouble du début

Au début avec le jeu de test (pierre, feuille, ciseaux) on avait des scores très faibles, que ce soit à l'entrainement, ou en phase de test

![image](https://user-images.githubusercontent.com/72098143/207849763-f4c398ee-62d6-4629-9452-82dc3fb74f62.png)

suite à une correction faites sur la dimension des jeu de données on obtient un score d'entrainement très élevé, c'est-à-dire 1 ou 0.999..., mais un score de test insuffisant, entre 0,5 et 0,7

![image](https://user-images.githubusercontent.com/72098143/207850481-86d87c30-c08b-45c2-b54e-4cfd45eaa4a5.png)

### Vers un résultat acceptable 

En changeant le type d'activation on a de `tanh` vers `relu` on a un changement drastique de résultat

![image](https://user-images.githubusercontent.com/72098143/207849589-1c9a6c74-c4f0-4036-8602-98769b5e174f.png)

Ce changement signifie qu'on passe d'une fonction `f(x) = tanh(x)` à `f(x) = max(0,x)`

> On ne parlera pas de `identity` (`f(x) = x`) qui a un résultat inférieur à 0,3. Pour `logistic` (`f(x) = 1/(1+exp(x))`) on a les mêmes résultats que pour tanh donc pour la suite on va obtimiser avec relu.

### Changement de dispositif neuronal

Après avoir tâtonné pour augmenté les scores de l'ia, une disposition semble se démarquer:
1 seul couche de neurone qui tant à s'approcher des multiple de 63.

> En testant 63, 128 et enfin 189 j'ai vu que le score tant vers 0.9 comme le montre la figure ci dessous.

![image](https://user-images.githubusercontent.com/72098143/207854788-1c6c6320-f968-44e1-93ef-0955193acd9a.png)

_ figure 128 neurones_

La présence de multiple couche n'augmentait pas le score bien au contraire on était plus vers les 0,87.

Aussi 189 neurones obtiens de façon plus récurrente un score de 0,91 donc c'est celui qu'on va garder.

## Conclusion

Au final on va garder comme configuration : 

* fonction d'activation : `relu, f(x) = max(0,x)`
* Le solveur : `Solveur Adam`
* Le ratio de test : `40% du jeu de test`
* Disposition des neurones : `1 couches de 189`

> Extrait de `config.py` : 

```Python
"""CONFIGURATION MODULE
"""

TEST_RATIO = 0.4

CEL_LAYER = (189,)

ACTIVATION = 'relu'

SOLVER = 'adam'
```
Cette configuration nous maintient à 0.91 de score de test et 1 d'entrainement ce qui est plutôt très satisfaisant.
