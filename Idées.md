# Solutions trouvés

## Connexion Bluetooth mobile Arduino

### Description

La solution serait de connecter le microcontrôleur à son mobile via le Bluetooth. Ainsi l'Arduino est une interface entre l'IA et le système mécanique envoyant les données capteur au téléphone et réceptionnant les données de commande du téléphone.

![image](https://user-images.githubusercontent.com/72098143/192240532-c2be0d9e-0b24-4ed9-b1fb-79845cd3c437.png)

_(figure 1) Schéma fonctionnel théorique_

![esp drawio](https://user-images.githubusercontent.com/72098143/195153590-ec0f641e-1698-4e65-a698-43d27ea24350.png)

_(figure 2) Schéma fonctionnel complet (ESP)_

### Avantages/inconvénients

Avantage :

- Palie le manque de mémoire et au manque de puissance de l'Arduino seul.
- Permet d'augmenter le complexité de l'algorithme.
- Mets a disposition une interface ludique et simple pour le jeune utilisateur et à ses parents.
- Le suivi d'apprentissage est plus accessibles pour l'utilisateur.

Inconvénients :

- Met à disposition un téléphone à un jeune enfant.
- La connexion Bluetooth risque d'être très consommatrice.
- Les données collecter risque être volumineuse pour un téléphone.

### Contrainte de développement

- L'IA doit apprendre de son utilisateur et ainsi les sauvegarder localement sur  le téléphone.
- L'application doit avoir une interface ludique et simple pour l'utilisateur.
> A noter que l'application pourra donner toutes les informations général de l'état de la prothèse et aussi voir ou elle en est dans son apprentissage.

## Arduino coupler à un lecteur SD

### Description

La solution serait d'ajouter un lecteur de carte SD pour pouvoir sauvegarder toutes les données. Ainsi on a en un seul block le microcontrôleur et l'IA.

![image](https://user-images.githubusercontent.com/72098143/192271432-a338224e-1ede-4f4d-87d1-b8dd754eebcd.png)

### Avantages/inconvénients

Avantages : 

- système indépendant (sans interaction extérieur) simple d'utilisation.

Inconvénients : 

- Système potentiellement lent à l'entrainement (CPU faible).
- Absence d'IHM pour l'utilisation.

### Contraintes de développement

Nécessité de suivre les langages compatibles avec Arduino pour le développement de l'IA. De plus le système doit complètement être indépendant
> Python est disponible mais pour Arduino ca risque être trop lourd contrairement au C/C++.

# Solution de départ

Pour le début du projet on va faire avec un ordinateur qui sert de cerveau et l'Arduino d'interface pour réfléchir a l'algorithme de l'IA.
Ainsi pour le fonctionnement du système on va avoir l'Arduino connecté en permanence en usb.

## Présentation fonctionnelle théorique

Le principe du système va être très proche de celui avec le téléphone mobile ainsi ce schéma fonctionnelle :

![image](https://user-images.githubusercontent.com/72098143/192517116-235562ef-43bc-4b36-a2dc-f1df2f6170fb.png)

On découpe en deux phase d'utilisation : 
- Une phase d'entrainement au branchement (pour recalibrer le système).
- Une phase d'utilisation comme entendu dans l'intitulé du projet.

## Objectifs

L'objectifs de ce modèle va être : 
- De mettre en place une acquisition correct dans l'Arduino pour la futur IA.
- Mettre en place les entrainements de l'IA avec les acquisitions faites (entrainements avec les données récolté des capteurs).
- Utilisations de l'IA avec une acquisition en direct avec des actions prédéfinis.

Ces 3 points sont les objectifs principaux de l'étape Initial qui a pour objectif de voir l'algorithmie générale du système.

## Les limites et futures objectifs

Une des grosses limites de ce système, c'est l'encombrement avec la nécessité d'avoir l'ordinateur branché sur l'Arduino. Une phase d'entrainement non rigoureuse pour une utilisation future vis à vis de l'enfant.

Ainsi, la possibilité d'externalisé la partie intelligente du système via le téléphone il va falloir voir ca faisabilité et voir quelle moyen de communication on peut utiliser entre celui ci et l'Arduino.
Pour la partie entrainement il faut mettre en place d'une procédure précise d'entrainement à répéter à chaque branchage d'électrode le tout de façon simple et ludique (animation du geste à faire + design accueillant).






 