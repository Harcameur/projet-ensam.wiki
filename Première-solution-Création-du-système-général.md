# Introduction

On va voir dans cette partie la création du système Arduino pour commencer à avoir une acquisition de données et préparer notre base de données.
Ensuite on va dimensionner l'IA et son système neuronal et l'entrainer a la détection sur courbe de valeur.

# Acquisition de données

## Arduino

### Introduction

Pour la suite nous avons d'abord pris en main de l'Arduino avec des exemples simples.
Une fois de retour sur le capteur EMG, on va reprendre le programme du rapport de l'année précédent  et le modifié à notre façon: 

### Branchement

Pour avoir une idée de à quoi ressemble le montage voici une photo:
![Image](https://user-images.githubusercontent.com/72098143/196209298-54e8e210-a454-496f-8b7a-f509f7f38d1e.jpeg)

### Code

```C
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue1 = analogRead(A0);
  int sensorValue2 = analogRead(A1);

  int valueCorrected1 = abs(sensorValue1 - 208);
  int valueCorrected2 = abs(sensorValue2 - 208);

  if (valueCorrected1 <= 6) {
    valueCorrected1 = 0;
  }

  if (valueCorrected2 <= 10) {
    valueCorrected2 = 0;
  }

  // Serial.print("Sensor1 Value: ");
  // Serial.println(valueCorrected1);
  // Serial.print("Sensor2 Value: ");
  Serial.println(valueCorrected2);
}
```
C'est la première version du programme ici,

> On remarque ici la présence de deux entrés analogiques c'est pour tester la différences entre les deux cartes. Pour la suite on va donc garder la carte en entré analogique en A1

Le programme se construit en 3 partie:
* L'acquisition des entrées analogiques : 
```C
  int sensorValue1 = analogRead(A0);
  int sensorValue2 = analogRead(A1);
```
* Centrage des données : 
```C
  int valueCorrected1 = abs(sensorValue1 - 208);
  int valueCorrected2 = abs(sensorValue2 - 208);
```
* Filtrage du bruit : 
```C
  if (valueCorrected1 <= 6) {
    valueCorrected1 = 0;
  }

  if (valueCorrected2 <= 10) {
    valueCorrected2 = 0;
  }
```

> A Noter qu'on risque modifier les valeurs des filtres au fur et à mesure des acquisitions sur l'ordinateur.

## Acquisition Python

### Introduction

Nous utilisons la bibliothèque Serial pour pouvoir récupérer les données que nous envoie l'Arduino via le port 'COM' notre outil se découpe en 3 parties:

* L'acquisition de données sur le port et sauvegarde dans un fichier csv
* Un 'plotter' pour observer les courbes de données
* Un typeur de données pour trier les courbes

### L'acquisition de données

### Le plotter

### Le typeur

Pour le début de l'expérience nous avons 3 types : Aucune action, serrer, ou écarter.
Voici des exemples de courbes obtenus sur les 3 types : 

![sans_bouger](https://user-images.githubusercontent.com/72098143/196213805-ef5ceee6-8621-409b-b748-3b5550dc1f3a.png)

_Figure : Aucune Action_

![serrer](https://user-images.githubusercontent.com/72098143/196213813-b7b2eb7a-ce0a-4ee2-ab60-499820cf6696.png)

_Figure : Action de serrer_

![ecarter](https://user-images.githubusercontent.com/72098143/196213821-515f74eb-0c8e-4ac3-a608-3d6fdb96ec72.png)

_Figure : Action d'écarter_

## Conclusions

On va commencer à faire des jeux de données pour passer à la partie IA et commencer à détecter l'action selon la courbe.
