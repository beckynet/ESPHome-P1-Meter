# ESPHome P1 Meter

Lecteur de port P1 de compteur électrique belge, réalisé avec un **Waveshare ESP32-C3-Zero** et ESPHome. La configuration publie les mesures dans Home Assistant et utilise le composant externe [`esphome-p1mini`](https://github.com/Beaky2000/esphome-p1mini).

## Contenu

- [`ores-c3.yaml`](ores-c3.yaml) : configuration ESPHome complète et capteurs OBIS.
- [`ORES-Boitier.stl`](ORES-Boitier.stl) et [`ORES-Couvercle.stl`](ORES-Couvercle.stl) : pièces imprimables du boîtier.
- [`ESP32-C3-Zero-Pinout.png`](ESP32-C3-Zero-Pinout.png) : brochage du module.
- [`RJ12-Brochage.svg`](RJ12-Brochage.svg) : photo du connecteur annotée avec les broches, les couleurs des fils et leurs connexions à l’ESP32-C3-Zero.
- [`RJ12.jpg`](RJ12.jpg) et [`RJ12 Pinout.txt`](RJ12%20Pinout.txt) : photo d’origine et brochage en texte.
- [`Matériel nécessaire et liens.txt`](Mat%C3%A9riel%20n%C3%A9cessaire%20et%20liens.txt) : liste de matériel et liens d’achat d’origine.
- `pictures/ESP32-C3-Zero.jpeg`, `pictures/Final.jpeg` et `pictures/Solder.jpeg` : photos du module, du montage terminé et des soudures.
- [`pictures/Placement-public.png`](pictures/Placement-public.png) : photo du compteur avec l’écran, le numéro de série et les codes d’identification masqués.

## Matériel

- Waveshare ESP32-C3-Zero. Le choix du C3 est lié à la limite d’alimentation de **250 mA** indiquée pour le port du compteur; l’ESP32-C6-Zero essayé ici ne fonctionnait pas.
- Connecteur RJ12 et câble UTP.
- Pince à sertir RJ11/RJ12/RJ45.
- Fer à souder et accessoires.
- Boîtier et couvercle imprimés à partir des fichiers STL fournis.

Les liens d’achat d’origine sont dans le fichier de matériel. Ils peuvent changer ou ne plus être disponibles.

## Câblage RJ12

![Brochage RJ12 annoté avec les couleurs de fils et les connexions ESP32-C3-Zero](RJ12-Brochage.svg)

| Broche P1 | Signal | Couleur notée | ESP32-C3-Zero |
| --- | --- | --- | --- |
| 1 | 5 V | Gris | 5 V |
| 2 | RTS | Cyan | GPIO4 |
| 3 | Masse données | Rouge | GND |
| 4 | Non connectée | Vert | — |
| 5 | TX compteur | Jaune | RX GPIO20 |
| 6 | GND | Bleu foncé | GND |

La configuration utilise aussi **GPIO5** comme RTS secondaire et **GPIO21** comme TX UART en sortie open-drain. Vérifier le brochage du connecteur et du compteur avant le raccordement.

## Configuration et installation

1. Copier `secrets.yaml.example` vers `secrets.yaml` dans le même dossier que `ores-c3.yaml`.
2. Remplacer toutes les valeurs d’exemple. Générer une clé API ESPHome valide et des mots de passe uniques pour OTA, le point d’accès de secours et le serveur web.
3. Ajouter `ores-c3.yaml` au tableau de bord ESPHome ou compiler avec ESPHome depuis le dossier du projet.
4. Flasher le Waveshare ESP32-C3-Zero, puis intégrer l’appareil à Home Assistant via l’API ESPHome.

Le fichier `secrets.yaml` est ignoré par Git. Ne pas y mettre les secrets dans un fichier suivi par Git.

## Détails de la configuration

- ESP-IDF pour ESP32-C3; UART à 115200 bauds.
- Intervalle de mise à jour des capteurs : 10 secondes; lecture P1 au minimum toutes les 5 secondes.
- API ESPHome chiffrée, OTA, Wi-Fi avec point d’accès de secours, portail captif et serveur web authentifié.
- LED RGB intégrée : bleu pendant la réception, vert après traitement lorsque le Wi-Fi est connecté, violet après traitement hors Wi-Fi, rouge en cas d’erreur de communication.
- Capteurs : courants, puissances importée/exportée, tensions par phase, énergies par tarif et par phase, énergie totale importée/exportée, tarif actif, demande moyenne et demande de pointe, ainsi que diagnostics Wi-Fi et disponibilité.
- Le composant `p1_mini` est récupéré depuis GitHub à la compilation.

## Dépendances et références

- [Waveshare ESP32-C3-Zero](https://docs.waveshare.com/ESP32-C3-Zero)
- [Composant ESPHome P1 Mini de Beaky2000](https://github.com/Beaky2000/esphome-p1mini)
- [Liste des codes OBIS](https://www.promotic.eu/en/pmdoc/Subsystems/Comm/PmDrivers/IEC62056_OBIS.htm)

## Licence

Aucune licence n’est spécifiée pour le moment. Les droits et conditions d’utilisation des fichiers matériels et de la configuration restent à préciser par l’auteur.
