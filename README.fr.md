🌐 [English](README.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · **Français** · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Български](README.bg.md) · [Українська](README.uk.md)

# 🏍️ SmartZT, application non officielle pour motos Zontes

[![Dernière version](https://img.shields.io/github/v/release/drkbcn/SmartZT)](https://github.com/drkbcn/SmartZT/releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/drkbcn/SmartZT/total)](https://github.com/drkbcn/SmartZT/releases)

Une application non officielle pour les motos Zontes. Elle se connecte au DVR en Wi-Fi et au module PKE en Bluetooth Low Energy. Elle fonctionne sur Android, iPhone et iPad.

> 🚀 **Disponible : [OpenLauncher](#openlauncher)**, un tableau de bord entièrement nouveau pour votre Zontes, installé depuis cette app.

| Moto | Caméra | Carburant | Écran | Réglages | À propos |
|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-about.png" width="130"> |
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-about.png" width="130"> |

Le thème clair, sombre ou système se choisit dans **Réglages › Thème**.

## Ce qu'elle fait

- **Moto** : d'abord votre moto et son état de connexion, avec un seul bouton
  **Se connecter à la moto**. Les commandes de verrouillage, déverrouillage,
  bouchon du réservoir et selle affichent leur progression pendant l'envoi, et
  l'éclairage d'ambiance se pilote via le module PKE, avec le même schéma de
  défi-réponse AES que l'application d'origine.
- **Caméra** : liste et télécharge les vidéos et photos des caméras avant et
  arrière du DVR, et les lit dans l'application.
- **Carburant** : un journal des pleins avec des statistiques de consommation
  et des graphiques dans le temps.
- **Écran** : l'état du tableau de bord (TFT) et différentes façons de l'utiliser :
  - **Duplication d'écran** : diffuse l'écran du téléphone sur le tableau de
    bord de la moto en Wi-Fi, avec fréquence d'images et débit
    réglables.
  - **Android Auto** : affiche Android Auto sur le tableau de
    bord, pour des applications de cartes et de musique comme Waze ou Spotify.
    Détails plus bas.
  - **CarPlay** (iOS) : projette CarPlay sur le tableau de bord et permet de le contrôler depuis le téléphone.
- **Réglages du véhicule** : lit et modifie les paramètres enregistrés dans le
  MCU de la moto (mode de clé, délai de verrouillage automatique, alarme ESS,
  alarme de frein à main, etc.).
- **Garage** : gérez plusieurs motos et passez de l'une à l'autre.
- **Configuration par QR** : l'appairage et les identifiants Wi-Fi se
  configurent en scannant un code QR, comme pour la configuration de la moto ou
  chez le concessionnaire.
- **Export/import de la configuration** : sauvegarde et restauration de la
  configuration de l'application via un code QR chiffré.
- **Mises à jour** : l'application consulte cette page pour trouver les
  nouvelles versions (au plus une fois par jour) et vous permet de télécharger,
  reporter ou ignorer une version. **Réglages › À propos** affiche aussi les
  notes de chaque version. Les versions Android n'expirent jamais.

## OpenLauncher

<p align="center"><a href="https://youtu.be/_W7RLz9z7lI"><img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/openlauncher.png" width="820" alt="OpenLauncher skins"></a></p>

<p align="center">▶️ <b><a href="https://youtu.be/_W7RLz9z7lI">Voyez-le en action sur YouTube</a></b></p>

**Un tableau de bord entièrement nouveau pour votre Zontes, installé depuis SmartZT.** OpenLauncher est une nouvelle interface open source pour l'écran TFT de la moto, écrite de zéro. Elle affiche les mêmes données en direct que l'écran d'origine (vitesse, régime, rapport engagé, carburant, températures, pression des pneus, feux et voyants, mode de conduite, trajet), et tout ce qui s'affiche vient d'un **skin** : le tableau de bord peut ressembler à ce que vous voulez.

- **Uniquement en RAM, rien à casser.** Rien n'est flashé ni écrit sur la moto : coupez et remettez le contact, et le tableau de bord d'origine revient, exactement comme avant.
- **S'installe depuis l'onglet Écran** via le Wi-Fi de la moto, en quelques secondes. Pas de concessionnaire, pas de câbles, pas de mise à jour du firmware.
- **7 skins intégrés** (OpenLauncher, Night Line, Twin Dials, Dual View, Cockpit, Race et Break My Wallet (BMW)). Changez-les directement sur la moto, ou envoyez les vôtres depuis le téléphone.
- **Les skins sont de simples fichiers** : cadrans, images, vos propres polices, animations, intros et effets demoscene à l'ancienne. Le guide pour créer le vôtre est fourni.
- **En plus** : un chronomètre au tour piloté par des appels de phare (dernier tour, meilleur tour et écart en direct), un chrono 0–100 km/h, la vitesse maximale et une fenêtre avec la caméra du DVR (encore en test).

**Il se met à jour tout seul.** SmartZT cherche un nouvel OpenLauncher au plus une fois par jour, le télécharge une seule fois et vérifie son checksum SHA-256 avant de l'envoyer au tableau de bord ; s'il en existe une version plus récente, une version obsolète n'est jamais envoyée. L'écran affiche la version installée et les nouveautés. La première fois, vous devez lire et accepter une clause de non-responsabilité : OpenLauncher est destiné aux essais sur circuit fermé, pas à la voie publique, et est fourni en l'état. Binaires, skins et conditions complètes : [OpenLauncher_ZT](https://github.com/drkbcn/OpenLauncher_ZT).

## Android Auto

Le téléphone joue le rôle de l'autoradio de la voiture : l'image d'Android Auto
est réencodée pour le tableau de bord et les appuis sur le tableau de bord lui
sont renvoyés. Le son des instructions de navigation et la musique continuent
de passer par le téléphone (par exemple vers un intercom Bluetooth dans le
casque).

- Android Auto doit être installé, et son *head unit server* développeur doit
  être lancé à la main : ouvrez les paramètres d'Android Auto, appuyez une
  dizaine de fois sur **Version**, puis utilisez le menu ⋮ › **Start head unit
  server**. L'application propose un raccourci vers ces paramètres. Android ne
  permet pas à une autre application de le lancer à votre place.
- L'écran d'Android Auto s'ouvre aussi sur le téléphone, où vous pouvez le
  toucher pour ouvrir des applications et des menus. Un bouton ✕ vous ramène à
  SmartZT sans arrêter la projection.
- **Essayer Android Auto sur ce téléphone** le lance sans aucune moto
  connectée.
- La taille de l'image (800×480, 1280×720 ou 1920×1080) se choisit dans
  l'onglet Écran. Les grandes tailles consomment plus de CPU et de batterie.
- Les boutons du guidon ne sont pas pris en charge : ces motos ne les envoient
  pas.

## CarPlay sur iOS

Avec iOS 16 ou version ultérieure, SmartZT peut projeter CarPlay sur le tableau de bord via le Wi-Fi de la moto. Enregistrez les identifiants du QR, connectez-vous au Wi-Fi de la moto lorsque cela est demandé, puis choisissez **CarPlay → TFT** dans l’onglet Écran. **CarPlay sur le téléphone** ouvre une vue tactile de la même session ; son bouton de fermeture met fin à la connexion. Le bouton de partage de la carte CarPlay permet d’envoyer le journal de diagnostic.

## iOS

- Moto, Caméra, Carburant, Garage, réglages du véhicule, configuration par QR, import/export, duplication d’écran et CarPlay sont disponibles.
- Android Auto, le HUD de navigation et Wi-Fi Direct ne sont pas disponibles sur iOS. Si nécessaire, connectez l’iPhone au Wi-Fi du DVR dans Réglages. La duplication d’écran iOS ne prend pas en charge les touches depuis le tableau de bord ; la vue CarPlay sur le téléphone est tactile.
- iOS 15 ou version ultérieure est requis ; la duplication d’écran et CarPlay nécessitent iOS 16 ou version ultérieure. L’installation nécessite un identifiant Apple et un ordinateur.

### Installation sur iPhone ou iPad (sideloading)

SmartZT n'est pas sur l'App Store. Le fichier `.ipa` de la page
[Releases](https://github.com/drkbcn/SmartZT/releases) s'installe avec votre
propre identifiant Apple grâce à
**[Impactor](https://github.com/claration/Impactor)**, un outil de
sideloading gratuit et open source :

1. Téléchargez `SmartZT-<version>.ipa` depuis la dernière version.
2. Installez Impactor depuis sa
   [page de releases](https://github.com/claration/Impactor/releases) :
   - **Windows :** installez d'abord [iTunes](https://support.apple.com/en-us/106372) ;
     Impactor utilise ses pilotes pour communiquer avec l'iPhone.
   - **macOS :** `brew install --cask impactor`, ou téléchargez-le.
   - **Linux :**
     [Flathub](https://flathub.org/apps/dev.khcrysalis.PlumeImpactor). Il a
     besoin de `usbmuxd`, déjà inclus dans la plupart des distributions.
3. Branchez l'iPhone en USB, déverrouillez-le et acceptez de faire confiance à
   l'ordinateur quand il le demande.
4. Ouvrez Impactor, connectez-vous avec votre identifiant Apple, choisissez le
   fichier `.ipa` de SmartZT et installez-le.
5. Sur iOS 16 ou ultérieur, activez **Réglages › Confidentialité et sécurité ›
   Mode développeur** (*Settings › Privacy & Security › Developer Mode*) et
   redémarrez le téléphone quand il le demande.
6. Si iOS indique que le développeur n'est pas approuvé, ouvrez **Réglages ›
   Général › VPN et gestion de l'appareil** (*Settings › General › VPN &
   Device Management*), touchez votre identifiant Apple et faites-lui
   confiance.

**Si Impactor affiche** `An Application Group with Identifier
'group.com.vitapps.smartzt.…' is not available`, réinstallez-la : cela peut
arriver lors de la première installation, et à la deuxième tentative le groupe
est déjà créé.

**Pour mettre à jour**, téléchargez le nouveau `.ipa` et installez-le
par-dessus l'actuel de la même façon.

### Durée de l'installation

| Option | S'ouvre encore pendant | Coût | Essayé avec SmartZT |
|---|---|---|---|
| Identifiant Apple gratuit (Impactor) | 7 jours, puis à renouveler | Gratuit | Oui |
| SideStore (identifiant Apple gratuit) | 7 jours, renouvelée sur l'iPhone | Gratuit | Non |
| Compte développeur Apple payant | 1 an | 99 USD par an | Non |
| TrollStore | N'expire jamais | Gratuit | Non (anciens iOS uniquement) |

**Identifiant Apple gratuit (7 jours).** Apple fait cesser l'ouverture de
l'application 7 jours après sa signature. Renouvelez-la avant, ou
réinstallez-la ; votre garage, vos réglages et votre journal des pleins sont
conservés.

- Impactor peut la renouveler pour vous : activez son option de renouvellement
  lors de l'installation. Sous Windows et macOS, il la renouvelle en
  arrière-plan tant que l'ordinateur est allumé et que l'iPhone est sur le même
  Wi-Fi ; sous Linux, seulement quand l'iPhone est branché par câble.
- Vous pouvez avoir au plus 3 applications installées en sideloading en même
  temps, et enregistrer seulement 10 identifiants d'app par semaine. SmartZT en
  utilise 2 : l'application et son extension de diffusion de l'écran.
- AltStore et Sideloadly fonctionnent de la même façon, mais n'ont pas encore
  été essayés.

**SideStore (7 jours, sans ordinateur).** [SideStore](https://sidestore.io)
s'installe sur l'iPhone et y re-signe vos applications, grâce à un VPN local sur
le téléphone lui-même (LocalDevVPN). Il faut un ordinateur une seule fois pour
l'installer (Impactor peut le faire) ; ensuite, il renouvelle SmartZT chaque
semaine tout seul, en Wi-Fi. Il utilise toujours un identifiant Apple gratuit :
les limites de 7 jours et de 3 applications restent, et SideStore compte
lui-même pour l'une des 3.

**Compte développeur Apple payant (1 an).** Avec un abonnement à
l'[Apple Developer Program](https://developer.apple.com/programs/) (99 USD par
an), connectez-vous à Impactor avec ce compte : l'application dure un an (moins
si l'abonnement se termine avant) et les limites de 3 applications et 10
identifiants disparaissent. Les étapes sont les mêmes.

**TrollStore (permanent, anciens iOS uniquement).**
[TrollStore](https://github.com/opa334/TrollStore) exploite une faille d'iOS
pour installer des applications qui n'expirent jamais, sans identifiant Apple.
Apple a corrigé la faille : il ne fonctionne que sur iOS 14.0 à 16.6.1, 16.7 RC
et 17.0, et jamais sur 16.7.x ni sur 17.0.1 et ultérieurs. La duplication
d'écran nécessite iOS 16 ; pour l'application complète, cela veut donc dire
iOS 16.0 à 16.6.1, 16.7 RC ou 17.0. Installez TrollStore avec le guide
d'[ios.cfw.guide](https://ios.cfw.guide/installing-trollstore), puis ouvrez
avec lui le `.ipa` de SmartZT. Pas encore essayé : la duplication d'écran a
besoin que l'application et son extension de diffusion partagent des données,
ce qui pourrait ne pas fonctionner avec TrollStore.

Évitez les services payants de « certificats de signature » : Apple les révoque
souvent, et l'application cesse de s'ouvrir sans prévenir.

### Duplication d'écran sur iOS

1. Rejoignez le Wi-Fi de la moto dans l'app Réglages d'iOS (SmartZT vous
   indique son nom et son mot de passe), puis revenez dans SmartZT.
2. Dans l'onglet **Écran**, lancez la duplication.
3. Dans la feuille de diffusion d'écran d'iOS, choisissez **SmartZT** et
   touchez le bouton pour démarrer la diffusion.
4. Gardez le téléphone déverrouillé. Tant qu'il est verrouillé, le tableau de
   bord affiche une image « téléphone verrouillé ». **Keep running when
   locked** (l'option est encore en anglais dans l'application) joue un son
   inaudible pour qu'iOS garde la duplication active ; cela consomme plus de
   batterie.

## Avant de commencer

Le contrôle BLE (verrouillage/déverrouillage, selle, bouchon du réservoir,
éclairage d'ambiance) nécessite une clé de chiffrement Zontes de 16 caractères
pour s'authentifier auprès du module PKE. Cette clé **n'est pas fournie avec
l'application** : sans elle, le contrôle BLE ne fonctionne pas.

## État

C'est un client obtenu par rétro-ingénierie : les trames BLE, le chiffrement et
l'API HTTP du DVR ont été déduits de l'application d'origine, et non d'une
documentation officielle. Attendez-vous à quelques imperfections avec des
combinaisons de moto et de firmware moins courantes.

## Installation

Ce dépôt n'héberge pas le code source, seulement des versions signées.

- **Android :** téléchargez le dernier APK depuis la page
  [Releases](https://github.com/drkbcn/SmartZT/releases) et installez-le
  par-dessus votre version actuelle ; votre garage, vos réglages et votre
  journal des pleins sont conservés. Les versions marquées *Pre-release* sont
  des bêtas et la vérification des mises à jour de l'application ne les
  propose pas.
- **iPhone et iPad :** voir
  [Installation sur iPhone ou iPad](#installation-sur-iphone-ou-ipad-sideloading).

## Langues

Anglais, espagnol, italien, portugais, français, allemand, grec, bulgare et
ukrainien. (Le grec, l'ukrainien et le bulgare utilisent la police du
système.)

## Remerciements

Merci à **crevi666** pour ses tests de CarPlay pendant son développement.

## Avertissement

Ce projet n'est ni affilié à Zontes, ni approuvé ni soutenu par Zontes.
Utilisez-le à vos propres risques.
