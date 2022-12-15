# Etude de l'IA

## Introduction

Ayant des soucis ave l'acquisition de données, je suis passé sur un jeu de données que j'ai trouvé en ligne https://www.kaggle.com/code/akshita72/hand-gesture-recognition-from-emg-signals/data dont je remercie le créateur de le laisser à disposition au public.

Le principe du jeu de donnée c'est d'avoir 64 points sur les signaux musculaires d'une personne et de détecter si la personne fait un signe:
`0 - Pierre` `1 - Ciseaux` `2 - Papier` `3 - Ok`

### Configuration

Au vu du jeu de données (de plutôt grande taille) le solver choisi est `adam`. Il est le plus adapté sur les jeu de grande taille et traite relatviement vite celle-ci.

> La configuration de l'ia est dans le fichier `data_analyse > ia_training > config.py` toutes les variables y sont stockés.
> https://github.com/Harcameur/projet-ensam/blob/main/data_analyse/ia_training/config.py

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

 
