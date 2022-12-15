# Etude de l'IA

## Introduction

## Optimisation

### Trouble du début

Au début avec le jeu de test (pierre, feuille, ciseaux) on avait des scores très faibles, que ce soit à l'entrainement, ou en phase de test

![image](https://user-images.githubusercontent.com/72098143/207849763-f4c398ee-62d6-4629-9452-82dc3fb74f62.png)

suite à une correction faites sur la dimension des jeu de données on obtient un score d'entrainement très élevé, c'est-à-dire 1 ou 0.999..., mais un score de test insuffisant, entre 0,4 et 0,6

![image](https://user-images.githubusercontent.com/72098143/207850481-86d87c30-c08b-45c2-b54e-4cfd45eaa4a5.png)

### Vers un résultat acceptable 

En changeant le type d'activation on a de `tanh` vers `relu` on a un changement drastique de résultat

![image](https://user-images.githubusercontent.com/72098143/207849589-1c9a6c74-c4f0-4036-8602-98769b5e174f.png)

Ce changement signifie qu'on passe d'une fonction `f(x) = tanh(x)` à `f(x) = max(0,x)`
