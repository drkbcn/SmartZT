🌐 [English](README.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Français](README.fr.md) · **Deutsch** · [Ελληνικά](README.el.md) · [Български](README.bg.md) · [Українська](README.uk.md)

# 🏍️ SmartZT, inoffizielle App für Zontes-Motorräder

[![Neueste Version](https://img.shields.io/github/v/release/drkbcn/SmartZT)](https://github.com/drkbcn/SmartZT/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/drkbcn/SmartZT/total)](https://github.com/drkbcn/SmartZT/releases)

Eine inoffizielle App für Zontes-Motorräder. Sie verbindet sich per WLAN mit dem DVR und per Bluetooth Low Energy mit dem PKE-Modul. Sie läuft auf Android, iPhone und iPad.

> 🚀 **Jetzt verfügbar: [OpenLauncher](#openlauncher)**, ein komplett neues Cockpit für Ihre Zontes, installiert mit dieser App.

| Motorrad | Kamera | Tanken | Bildschirm | Einstellungen | Über |
|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-about.png" width="130"> |
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-about.png" width="130"> |

Helles, dunkles oder System-Design wählst du unter **Einstellungen › Design**.

## Was sie kann

- **Motorrad**: zuerst dein Motorrad und sein Verbindungsstatus, mit einem
  einzigen Button **Mit Motorrad verbinden**. Sperren, Entsperren, Tankdeckel
  und Sitzbank zeigen den Fortschritt, während der Befehl gesendet wird, und
  das Ambientelicht wird über das PKE-Modul gesteuert, mit demselben
  AES-Challenge-Response-Verfahren wie die Original-App.
- **Kamera**: listet die Videos und Fotos der Front- und Heckkamera des DVR
  auf, lädt sie herunter und spielt sie in der App ab.
- **Tanken**: ein Tankbuch mit Verbrauchsstatistiken und Diagrammen über die
  Zeit.
- **Bildschirm**: der Status des Cockpits (TFT) und Möglichkeiten, es zu nutzen:
  - **Bildschirmspiegelung**: überträgt den Handybildschirm per Wi-Fi
    auf das Cockpit des Motorrads, mit einstellbarer Bildrate und Bitrate.
  - **Android Auto**: zeigt Android Auto im Cockpit an, für
    Karten- und Musik-Apps wie Waze oder Spotify. Details weiter unten.
  - **CarPlay** (iOS): zeigt CarPlay im Cockpit und erlaubt die Bedienung über das Telefon.
- **Fahrzeugeinstellungen**: liest und ändert Parameter, die in der MCU des
  Motorrads gespeichert sind (Schlüsselmethode, Zeit bis zur automatischen
  Sperre, ESS-Alarm, Handbremsalarm usw.).
- **Garage**: verwalte mehr als ein Motorrad und wechsle zwischen ihnen.
- **Einrichtung per QR**: Kopplung und WLAN-Zugangsdaten werden durch das
  Scannen eines QR-Codes eingerichtet, so wie bei der Konfiguration des
  Motorrads oder beim Händler.
- **Konfiguration exportieren/importieren**: Sicherung und Wiederherstellung
  der App-Konfiguration über einen verschlüsselten QR-Code.
- **Updates**: die App prüft diese Seite auf neue Versionen (höchstens einmal
  am Tag) und lässt dich eine Version herunterladen, verschieben oder
  überspringen. **Einstellungen › Über** zeigt auch die Versionshinweise.
  Android-Versionen laufen nie ab.

## OpenLauncher

<p align="center"><a href="https://youtu.be/_W7RLz9z7lI"><img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/openlauncher.png" width="820" alt="OpenLauncher skins"></a></p>

<p align="center">▶️ <b><a href="https://youtu.be/_W7RLz9z7lI">Sehen Sie es in Aktion auf YouTube</a></b></p>

**Ein komplett neues Cockpit für Ihre Zontes, installiert mit SmartZT.** OpenLauncher ist eine neue Open-Source-Oberfläche für das TFT-Display des Motorrads, von Grund auf neu geschrieben. Es zeigt dieselben Live-Daten wie die Werksanzeige (Geschwindigkeit, Drehzahl, Gang, Tankinhalt, Temperaturen, Reifendruck, Licht- und Warnanzeigen, Fahrmodus, Tageskilometer), und alles auf dem Bildschirm stammt aus einem **Skin**: Das Cockpit kann also so aussehen, wie Sie möchten.

- **Nur im RAM, nichts kann kaputtgehen.** Auf dem Motorrad wird nichts geflasht oder gespeichert: Zündung aus und wieder an, und das Werks-Cockpit ist zurück, genau wie vorher.
- **Installation über den Tab Bildschirm** per WLAN des Motorrads, in Sekunden. Kein Händler, keine Kabel, kein Firmware-Update.
- **7 eingebaute Skins** (OpenLauncher, Night Line, Twin Dials, Dual View, Cockpit, Race und Break My Wallet (BMW)). Wechseln Sie sie direkt am Motorrad oder laden Sie eigene vom Handy hoch.
- **Skins sind einfache Dateien**: Instrumente, Bilder, eigene Schriften, Animationen, Intros und Demoszene-Effekte der alten Schule. Eine Anleitung für eigene Skins ist dabei.
- **Extras**: eine Rundenzeitmessung per Lichthupe (letzte Runde, beste Runde und Live-Differenz), eine 0–100-km/h-Messung, Höchstgeschwindigkeit und ein Fenster mit der DVR-Kamera (noch im Test).

**Es hält sich selbst aktuell.** SmartZT sucht höchstens einmal täglich nach einem neuen OpenLauncher, lädt ihn einmal herunter und prüft seine SHA-256-Prüfsumme, bevor er an das Cockpit gesendet wird; gibt es eine neuere Version, wird nie eine veraltete gesendet. Der Bildschirm zeigt die installierte Version und die Neuerungen. Beim ersten Mal müssen Sie einen Haftungsausschluss lesen und akzeptieren: OpenLauncher ist für Tests auf geschlossenem Gelände gedacht, nicht für öffentliche Straßen, und wird wie besehen bereitgestellt. Binärdateien, Skins und vollständige Bedingungen: [OpenLauncher_ZT](https://github.com/drkbcn/OpenLauncher_ZT).

## Android Auto

Das Handy übernimmt die Rolle des Autoradios: das Bild von Android Auto wird
für das Cockpit neu kodiert, und Berührungen im Cockpit werden zurückgeschickt.
Navigationsansagen und Musik kommen weiterhin aus dem Handy (zum Beispiel über
ein Bluetooth-Headset im Helm).

- Android Auto muss installiert sein, und sein *Head Unit Server* für
  Entwickler muss von Hand gestartet werden: öffne die Einstellungen von
  Android Auto, tippe etwa zehnmal auf **Version** und wähle dann im Menü ⋮ ›
  **Start head unit server**. Die App hat eine Verknüpfung zu diesen
  Einstellungen. Android erlaubt keiner anderen App, ihn für dich zu starten.
- Der Android-Auto-Bildschirm öffnet sich auch auf dem Handy, wo du ihn
  antippen kannst, um Apps und Menüs zu öffnen. Ein ✕-Button bringt dich zu
  SmartZT zurück, ohne die Projektion zu beenden.
- **Android Auto auf diesem Handy testen** startet es ohne verbundenes
  Motorrad.
- Die Bildgröße (800×480, 1280×720 oder 1920×1080) wählst du im Tab
  Bildschirm. Größere Auflösungen kosten mehr CPU und Akku.
- Lenkertasten werden nicht unterstützt: diese Motorräder senden sie nicht.

## CarPlay auf iOS

Ab iOS 16 kann SmartZT CarPlay über das WLAN des Motorrads auf das Cockpit übertragen. Speichere die Zugangsdaten aus dem QR-Code, verbinde dich nach Aufforderung mit dem Motorrad-WLAN und wähle **CarPlay → TFT** im Reiter Bildschirm. **CarPlay auf dem Telefon** öffnet eine berührbare Ansicht derselben Sitzung; die Schließen-Schaltfläche beendet die Verbindung. Über die Teilen-Schaltfläche der CarPlay-Karte lässt sich das Diagnoseprotokoll senden.

## iOS

- Verfügbar sind Moto, Kamera, Kraftstoff, Garage, Fahrzeugeinstellungen, QR-Einrichtung, Import und Export, Bildschirmspiegelung und CarPlay.
- Android Auto, Navigations-HUD und Wi-Fi Direct sind auf iOS nicht verfügbar. Verbinde das iPhone bei Aufforderung in den Einstellungen mit dem DVR-WLAN. Die iOS-Bildschirmspiegelung unterstützt keine Berührung vom Cockpit aus; die CarPlay-Ansicht auf dem Telefon ist berührbar.
- Erforderlich ist iOS 15 oder neuer; Bildschirmspiegelung und CarPlay benötigen iOS 16 oder neuer. Für die Installation sind eine Apple-ID und ein Computer erforderlich.

### Installation auf iPhone oder iPad (Sideloading)

SmartZT ist nicht im App Store. Die `.ipa` von der Seite
[Releases](https://github.com/drkbcn/SmartZT/releases) installierst du mit
deiner eigenen Apple-ID über
**[Impactor](https://github.com/claration/Impactor)**, ein kostenloses
Open-Source-Tool für Sideloading:

1. Lade `SmartZT-<Version>.ipa` aus der neuesten Version herunter.
2. Installiere Impactor von seiner
   [Release-Seite](https://github.com/claration/Impactor/releases):
   - **Windows:** installiere zuerst [iTunes](https://support.apple.com/en-us/106372);
     Impactor nutzt dessen Treiber, um mit dem iPhone zu sprechen.
   - **macOS:** `brew install --cask impactor`, oder lade es herunter.
   - **Linux:**
     [Flathub](https://flathub.org/apps/dev.khcrysalis.PlumeImpactor). Es
     braucht `usbmuxd`, das die meisten Distributionen schon mitbringen.
3. Schließe das iPhone per USB an, entsperre es und tippe auf **Vertrauen**,
   wenn es nach dem Computer fragt.
4. Öffne Impactor, melde dich mit deiner Apple-ID an, wähle die `.ipa` von
   SmartZT und installiere sie.
5. Ab iOS 16 aktivierst du **Einstellungen › Datenschutz & Sicherheit ›
   Entwicklermodus** (*Settings › Privacy & Security › Developer Mode*) und
   startest das Handy neu, wenn es danach fragt.
6. Wenn iOS meldet, dass dem Entwickler nicht vertraut wird, öffne
   **Einstellungen › Allgemein › VPN & Geräteverwaltung** (*Settings ›
   General › VPN & Device Management*), tippe auf deine Apple-ID und vertraue
   ihr.

**Wenn Impactor** `An Application Group with Identifier
'group.com.vitapps.smartzt.…' is not available` **anzeigt**, installiere sie
einfach noch einmal: das kann bei der ersten Installation passieren, und beim
zweiten Versuch ist die Gruppe schon angelegt.

**Zum Aktualisieren** lädst du die neue `.ipa` herunter und installierst sie
auf dieselbe Weise über die aktuelle.

### Wie lange die Installation hält

| Option | Lässt sich öffnen für | Kosten | Mit SmartZT getestet |
|---|---|---|---|
| Kostenlose Apple-ID (Impactor) | 7 Tage, dann erneuern | Kostenlos | Ja |
| SideStore (kostenlose Apple-ID) | 7 Tage, auf dem iPhone erneuert | Kostenlos | Nein |
| Kostenpflichtiges Apple-Entwicklerkonto | 1 Jahr | 99 USD pro Jahr | Nein |
| TrollStore | Läuft nie ab | Kostenlos | Nein (nur ältere iOS-Versionen) |

**Kostenlose Apple-ID (7 Tage).** Apple sorgt dafür, dass sich die App 7 Tage
nach dem Signieren nicht mehr öffnen lässt. Erneuere sie vorher oder installiere
sie erneut; Garage, Einstellungen und Tankbuch bleiben erhalten.

- Impactor kann sie für dich erneuern: Schalte beim Installieren seine
  Erneuerungsoption ein. Unter Windows und macOS erneuert es sie dann im
  Hintergrund, solange der Computer läuft und das iPhone im selben WLAN ist;
  unter Linux nur, solange das iPhone per Kabel verbunden ist.
- Es können höchstens 3 per Sideloading installierte Apps gleichzeitig vorhanden
  sein, und pro Woche lassen sich nur 10 App-IDs registrieren. SmartZT braucht
  2: die App und ihre Erweiterung für die Bildschirmübertragung.
- AltStore und Sideloadly funktionieren genauso, wurden aber noch nicht
  getestet.

**SideStore (7 Tage, ohne Computer).** [SideStore](https://sidestore.io) läuft
auf dem iPhone und signiert deine Apps dort neu, über ein lokales VPN auf dem
Telefon selbst (LocalDevVPN). Einen Computer brauchst du nur einmal, um es zu
installieren (Impactor kann das); danach erneuert es SmartZT jede Woche von
selbst über WLAN. Es nutzt weiterhin eine kostenlose Apple-ID, die Grenzen von 7
Tagen und 3 Apps bleiben also, und SideStore zählt selbst als eine der 3.

**Kostenpflichtiges Apple-Entwicklerkonto (1 Jahr).** Mit einer Mitgliedschaft
im [Apple Developer Program](https://developer.apple.com/programs/) (99 USD pro
Jahr) meldest du dich in Impactor mit diesem Konto an: Die App hält ein Jahr
(weniger, wenn die Mitgliedschaft früher endet), und die Grenzen von 3 Apps und
10 IDs entfallen. Die Schritte sind dieselben.

**TrollStore (dauerhaft, nur ältere iOS-Versionen).**
[TrollStore](https://github.com/opa334/TrollStore) nutzt einen iOS-Fehler, um
Apps ohne Apple-ID so zu installieren, dass sie nie ablaufen. Apple hat den
Fehler behoben, deshalb funktioniert es nur unter iOS 14.0 bis 16.6.1, 16.7 RC
und 17.0, und nie unter 16.7.x oder 17.0.1 und neuer. Die Bildschirmspiegelung
braucht iOS 16, für die ganze App heißt das also iOS 16.0 bis 16.6.1, 16.7 RC
oder 17.0. Installiere TrollStore mit der Anleitung von
[ios.cfw.guide](https://ios.cfw.guide/installing-trollstore) und öffne damit die
SmartZT-`.ipa`. Ungetestet: Für die Bildschirmspiegelung müssen die App und ihre
Übertragungserweiterung Daten teilen, und das funktioniert unter TrollStore
womöglich nicht.

Meide kostenpflichtige „Signaturzertifikat“-Dienste: Apple widerruft sie oft,
und die App lässt sich dann ohne Vorwarnung nicht mehr öffnen.

### Bildschirmspiegelung auf iOS

1. Verbinde dich in der Einstellungen-App von iOS mit dem WLAN des Motorrads
   (SmartZT zeigt dir Name und Passwort) und kehre dann zu SmartZT zurück.
2. Starte im Tab **Bildschirm** die Spiegelung.
3. Wähle im Bildschirmübertragungs-Fenster von iOS **SmartZT** und tippe auf
   den Button, um die Übertragung zu starten.
4. Lass das Handy entsperrt. Solange es gesperrt ist, zeigt das Cockpit ein
   Bild „Handy gesperrt“. **Keep running when locked** (die Option ist in der
   App noch auf Englisch) spielt unhörbaren Ton ab, damit iOS die Spiegelung
   am Leben hält; das kostet mehr Akku.

## Bevor du loslegst

Die BLE-Steuerung (Sperren/Entsperren, Sitzbank, Tankdeckel, Ambientelicht)
braucht einen 16-stelligen Zontes-Schlüssel, um sich beim PKE-Modul zu
authentifizieren. Dieser Schlüssel wird **nicht mit der App verteilt**: ohne
ihn funktioniert die BLE-Steuerung nicht.

## Status

Dies ist ein per Reverse Engineering entstandener Client: die BLE-Frames, die
Verschlüsselung und die HTTP-API des DVR wurden aus der Original-App
abgeleitet, nicht aus offizieller Dokumentation. Bei selteneren Kombinationen
aus Motorrad und Firmware kann es Macken geben.

## Installation

Dieses Repository enthält nicht den Quellcode, sondern nur signierte Builds.

- **Android:** lade das neueste APK von der Seite
  [Releases](https://github.com/drkbcn/SmartZT/releases) herunter und
  installiere es über deine aktuelle Version; Garage, Einstellungen und
  Tankbuch bleiben erhalten. Als *Pre-release* markierte Versionen sind Betas
  und werden von der Update-Prüfung der App nicht angeboten.
- **iPhone und iPad:** siehe
  [Installation auf iPhone oder iPad](#installation-auf-iphone-oder-ipad-sideloading).

## Sprachen

Englisch, Spanisch, Italienisch, Portugiesisch, Französisch, Deutsch,
Griechisch, Bulgarisch und Ukrainisch. (Griechisch, Ukrainisch und Bulgarisch
nutzen die Systemschrift.)

## Danksagung

Danke an **crevi666** für das Testen von CarPlay während der Entwicklung.

## Haftungsausschluss

Dieses Projekt steht in keiner Verbindung zu Zontes und wird von Zontes weder
unterstützt noch empfohlen. Die Nutzung erfolgt auf eigene Gefahr.
