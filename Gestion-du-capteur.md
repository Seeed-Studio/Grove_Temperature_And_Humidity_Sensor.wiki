Cette page traite de comment les données sont lues à partir du capteur et envoyées vers l'API.

# Nécessaire avant l'installation

## Matériel utilisé
* MRKFOX 1200
* MKRFOX Connector Carrier
* [Capteur de température et d'humidité DHT11](https://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor/#play-with-arduino)

## Programmes utilisés
* [Arduino](https://www.arduino.cc/en/software/#download)
* [Visual Studio Code + extension Arduino](https://code.visualstudio.com/download)

## Bibliothèque nécessaire
* [DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library)
* [Adafruit Sensor](https://github.com/adafruit/Adafruit_Sensor)

# Premier lancement

## Arduino
Le logiciel Arduino doit être impérativement installé et lancé avant l'extension Arduino sur Visual Studio Code pour que celle-ci s'installe sans problèmes.
### Installations des outils de prise en charge MRKFox
Lors du premier lancement de l'IDE Arduino si la carte est branchée une fenêtre permettant l'installation d'outils pour prendre en charge la carte MRKFox 1200, il faut accepter leurs installation pour que la carte fonctionne correctement.
### Installation des bibliothèques
Il faut se rendre sur les dépôts GitHub respectifs des bibliothèques et les télécharger sous formes de .ZIP puis se rendre dans Arduino cliquer sur l'onglet Croquis -> inclure une bibliothèque -> Ajouter la bibliothèque .ZIP et sélectionner les bibliothèques précédemment téléchargées. La procédure est la même pour n'importe quelle bibliothèque sous forme de .ZIP.

### Réglage du port
Si le port de communication ne c'est pas réglé automatiquement il faut se rendre dans l'onglet Outils -> Port et sélectionner le port ou le nom de la carte est affiché. Si le nom de la carte n'apparait c'est qu'elle n'est pas reconnu par Arduino il faut sans doute installer les outils de prise en charge.

## Visual Studio Code
Effectuer l'installation du logiciel Arduino avant d'installer l'extension Arduino sur Visual Studio Code.
### Installation de l'extension Arduino
Pour installation l'extension Arduino il faut se rendre dans l'onglet situé à gauche Extension et rechercher Arduino puis cliquer sur Install si tout se passe bien celle-ci devrait s'installer rapidement, si ce n'est pas le cas il se peut qu'un proxy bloque l'installation, il faut essayer de passer par un autre réseau pour contourner le proxy.
### Installation d'une bibliothèque à partir de l'extension Arduino
Pour installer une bibliothèque à partir de l'extension Arduino il faut passer par le gestionnaire de bibliothèque pour se faire il presser la touche F1 tout en ayant sélectionné l'extension Arduino cela va ouvrir l'outil de recherche dans lequel il faut taper Library et sélectionner Library manager, celui-ci va s'ouvrir et permettra de sélectionner les extensions que l'on souhaite installer. Pour ouvrir le gestionnaire de bibliothèque sans avoir à sélectionner l'extension Arduino il faut préciser lors de la recherche à la fonction de quelle extension on souhaite accéder, exemple : >Arduino:Library Manager.⚠️ Il faut commencer la recherche par >.


