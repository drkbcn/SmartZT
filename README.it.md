🌐 [English](README.md) · [Español](README.es.md) · **Italiano** · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Български](README.bg.md) · [Українська](README.uk.md)

# 🏍️ SmartZT, app non ufficiale per moto Zontes

[![Ultima versione](https://img.shields.io/github/v/release/drkbcn/SmartZT)](https://github.com/drkbcn/SmartZT/releases/latest)
[![Download](https://img.shields.io/github/downloads/drkbcn/SmartZT/total)](https://github.com/drkbcn/SmartZT/releases)

Un’app non ufficiale per moto Zontes. Si collega al DVR via Wi-Fi e al modulo PKE via Bluetooth Low Energy. Funziona su Android, iPhone e iPad.

> 🚀 **Già disponibile: [OpenLauncher](#openlauncher)**, un cruscotto completamente nuovo per la tua Zontes, da installare con questa app.

| Moto | Camera | Carburante | Schermo | Impostazioni | Informazioni |
|:-:|:-:|:-:|:-:|:-:|:-:|
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/dark-about.png" width="130"> |
| <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-moto.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-camera.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-fuel.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-screen.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-settings.png" width="130"> | <img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/light-about.png" width="130"> |

Il tema chiaro, scuro o di sistema si sceglie in **Impostazioni › Tema**.

## Cosa fa

- **Moto**: prima la tua moto e il suo stato di connessione, con un solo
  pulsante **Connetti alla moto**. I comandi di blocco, sblocco, tappo del
  serbatoio e sella mostrano l'avanzamento mentre il comando viene inviato, e
  la luce ambiente si controlla tramite il modulo PKE, con lo stesso schema
  challenge-response AES dell'app originale.
- **Camera**: elenca e scarica video e foto delle telecamere anteriore e
  posteriore del DVR, e li riproduce nell'app.
- **Carburante**: un registro dei rifornimenti con statistiche sui consumi e
  grafici nel tempo.
- **Schermo**: lo stato del cruscotto (TFT) e modi per usarlo:
  - **Duplicazione schermo**: trasmette lo schermo del telefono al cruscotto
    della moto via Wi-Fi, con frame rate e bitrate regolabili.
  - **Android Auto**: porta Android Auto sul cruscotto, per
    app di mappe e musica come Waze o Spotify. Dettagli più sotto.
  - **CarPlay** (iOS): proietta CarPlay sul cruscotto e permette di controllarlo dal telefono.
- **Impostazioni veicolo**: legge e modifica i parametri salvati nella MCU
  della moto (metodo della chiave, tempo di blocco automatico, allarme ESS,
  allarme del freno di stazionamento, ecc.).
- **Garage**: gestisci più di una moto e passa dall'una all'altra.
- **Configurazione tramite QR**: l'abbinamento e le credenziali Wi-Fi si
  impostano scansionando un codice QR, come nella configurazione della moto o
  del concessionario.
- **Esporta/importa configurazione**: backup e ripristino della
  configurazione dell'app tramite un codice QR cifrato.
- **Aggiornamenti**: l'app controlla questa pagina per nuove versioni (al
  massimo una volta al giorno) e ti permette di scaricarle, rimandarle o
  saltarle. **Impostazioni › Informazioni** mostra anche le note di ogni
  versione. Le versioni Android non scadono mai.

## OpenLauncher

<p align="center"><a href="https://youtu.be/_W7RLz9z7lI"><img src="https://raw.githubusercontent.com/drkbcn/SmartZT/main/screenshots/openlauncher.png" width="820" alt="OpenLauncher skins"></a></p>

<p align="center">▶️ <b><a href="https://youtu.be/_W7RLz9z7lI">Guardalo in azione su YouTube</a></b></p>

**Un cruscotto completamente nuovo per la tua Zontes, installato da SmartZT.** OpenLauncher è una nuova interfaccia open source per il display TFT della moto, scritta da zero. Mostra gli stessi dati in tempo reale dello schermo di fabbrica (velocità, giri, marcia, carburante, temperature, pressione degli pneumatici, luci e spie, modalità di guida, parziale) e tutto ciò che appare sullo schermo viene da una **skin**, quindi il cruscotto può avere l'aspetto che preferisci.

- **Solo in RAM, niente da rompere.** Sulla moto non viene scritto nulla: spegni e riaccendi il quadro e torna il cruscotto di fabbrica, esattamente com'era.
- **Si installa dalla scheda Schermo** tramite il Wi-Fi della moto, in pochi secondi. Niente concessionario, niente cavi, nessun aggiornamento del firmware.
- **7 skin incluse** (OpenLauncher, Night Line, Twin Dials, Dual View, Cockpit, Race e Break My Wallet (BMW)). Cambiale direttamente sulla moto o carica le tue dal telefono.
- **Le skin sono semplici file**: strumenti, immagini, i tuoi font, animazioni, intro ed effetti demoscene vecchia scuola. Include la guida per crearne una tua.
- **Extra**: un cronometro sul giro comandato dal lampeggio degli abbaglianti (ultimo giro, giro migliore e distacco in tempo reale), un cronometro 0–100 km/h, la velocità massima e una finestra con la telecamera del DVR (ancora in fase di test).

**Si aggiorna da solo.** SmartZT cerca un nuovo OpenLauncher al massimo una volta al giorno, lo scarica una sola volta e verifica il checksum SHA-256 prima di inviarlo al cruscotto; se esiste una versione più recente, non viene mai inviata una obsoleta. La schermata mostra la versione installata e le novità. La prima volta devi leggere e accettare un'esclusione di responsabilità: OpenLauncher è per prove su circuito chiuso, non per la strada pubblica, ed è fornito così com'è. Binari, skin e condizioni complete: [OpenLauncher_ZT](https://github.com/drkbcn/OpenLauncher_ZT).

## Android Auto

Il telefono fa da unità principale dell'auto: l'immagine di Android Auto viene
ricodificata per il cruscotto e i tocchi sul cruscotto le vengono rimandati.
L'audio delle indicazioni di navigazione e la musica continuano a uscire dal
telefono (per esempio verso un interfono Bluetooth nel casco).

- Android Auto deve essere installato, e il suo *head unit server* per
  sviluppatori va avviato a mano: apri le impostazioni di Android Auto, tocca
  **Versione** una decina di volte, poi usa il menu ⋮ › **Start head unit
  server**. L'app ha una scorciatoia per quelle impostazioni. Android non
  permette a un'altra app di avviarlo al posto tuo.
- La schermata di Android Auto si apre anche sul telefono, dove puoi toccarla
  per aprire app e menu. Un pulsante ✕ ti riporta a SmartZT senza fermare la
  proiezione.
- **Prova Android Auto su questo telefono** lo avvia senza nessuna moto
  collegata.
- La dimensione dell'immagine (800×480, 1280×720 o 1920×1080) si sceglie nella
  scheda Schermo. Le dimensioni più grandi consumano più CPU e batteria.
- I pulsanti sul manubrio non sono supportati: queste moto non li inviano.

## CarPlay su iOS

Con iOS 16 o successivo, SmartZT può proiettare CarPlay sul cruscotto tramite il Wi-Fi della moto. Salva le credenziali del QR, collegati al Wi-Fi quando richiesto e seleziona **CarPlay → TFT** nella scheda Schermo. **CarPlay sul telefono** apre una vista touch della stessa sessione; il pulsante di chiusura termina la connessione. Il pulsante di condivisione permette di inviare il registro diagnostico di CarPlay.

## iOS

- Sono disponibili Moto, Fotocamera, Carburante, Garage, impostazioni della moto, configurazione QR, importazione ed esportazione, duplicazione dello schermo e CarPlay.
- Android Auto, HUD di navigazione e Wi-Fi Direct non sono disponibili su iOS. Se richiesto, collega l’iPhone al Wi-Fi del DVR nelle Impostazioni. La duplicazione iOS non supporta il tocco dal cruscotto; la vista CarPlay sul telefono è touch.
- Servono iOS 15 o successivo; duplicazione e CarPlay richiedono iOS 16 o successivo. Per l’installazione servono un Apple ID e un computer.

### Installazione su iPhone o iPad (sideloading)

SmartZT non è sull'App Store. Il file `.ipa` della pagina
[Releases](https://github.com/drkbcn/SmartZT/releases) si installa con il tuo
Apple ID usando **[Impactor](https://github.com/claration/Impactor)**, uno
strumento di sideloading gratuito e open source:

1. Scarica `SmartZT-<versione>.ipa` dall'ultima versione.
2. Installa Impactor dalla sua
   [pagina delle release](https://github.com/claration/Impactor/releases):
   - **Windows:** installa prima [iTunes](https://support.apple.com/en-us/106372);
     Impactor usa i suoi driver per comunicare con l'iPhone.
   - **macOS:** `brew install --cask impactor`, oppure scaricalo.
   - **Linux:**
     [Flathub](https://flathub.org/apps/dev.khcrysalis.PlumeImpactor). Serve
     `usbmuxd`, già incluso nella maggior parte delle distribuzioni.
3. Collega l'iPhone via USB, sbloccalo e tocca **Autorizza** quando chiede se
   fidarsi del computer.
4. Apri Impactor, accedi con il tuo Apple ID, scegli il file `.ipa` di
   SmartZT e installalo.
5. Su iOS 16 o successivo, attiva **Impostazioni › Privacy e sicurezza ›
   Modalità sviluppatore** (*Settings › Privacy & Security › Developer Mode*)
   e riavvia il telefono quando richiesto.
6. Se iOS dice che lo sviluppatore non è attendibile, apri **Impostazioni ›
   Generali › VPN e gestione dispositivi** (*Settings › General › VPN & Device
   Management*), tocca il tuo Apple ID e autorizzalo.

**Se Impactor mostra** `An Application Group with Identifier
'group.com.vitapps.smartzt.…' is not available`, installala di nuovo: può
succedere alla prima installazione, e al secondo tentativo il gruppo è già
stato creato.

**Per aggiornare**, scarica il nuovo `.ipa` e installalo sopra quello attuale
allo stesso modo.

### Quanto dura l'installazione

| Opzione | Continua ad aprirsi per | Costo | Provato con SmartZT |
|---|---|---|---|
| Apple ID gratuito (Impactor) | 7 giorni, poi va rinnovata | Gratis | Sì |
| SideStore (Apple ID gratuito) | 7 giorni, rinnovata sull'iPhone | Gratis | No |
| Account sviluppatore Apple a pagamento | 1 anno | 99 USD all'anno | No |
| TrollStore | Non scade mai | Gratis | No (solo iOS meno recenti) |

**Apple ID gratuito (7 giorni).** Apple fa smettere di aprirsi l'app 7 giorni
dopo la firma. Rinnovala prima, oppure reinstallala; garage, impostazioni e
registro dei rifornimenti vengono mantenuti.

- Impactor può rinnovarla per te: attiva la sua opzione di rinnovo quando la
  installi. Su Windows e macOS la rinnova in background finché il computer è
  acceso e l'iPhone è sulla stessa rete Wi-Fi; su Linux, solo mentre l'iPhone è
  collegato via cavo.
- Si possono avere al massimo 3 app installate in sideloading
  contemporaneamente, e registrare solo 10 identificativi di app a settimana.
  SmartZT ne usa 2: l'app e la sua estensione di trasmissione dello schermo.
- AltStore e Sideloadly funzionano allo stesso modo, ma non sono ancora stati
  provati.

**SideStore (7 giorni, senza computer).** [SideStore](https://sidestore.io) vive
sull'iPhone e rifirma lì le tue app, tramite una VPN locale sul telefono stesso
(LocalDevVPN). Serve un computer una sola volta per installarlo (Impactor può
farlo); da lì in poi rinnova SmartZT ogni settimana da solo via Wi-Fi. Usa
comunque un Apple ID gratuito, quindi i limiti di 7 giorni e 3 app restano, e
SideStore stesso conta come una delle 3.

**Account sviluppatore Apple a pagamento (1 anno).** Con l'iscrizione
all'[Apple Developer Program](https://developer.apple.com/programs/) (99 USD
all'anno), accedi a Impactor con quell'account: l'app dura un anno (meno se
l'iscrizione finisce prima) e spariscono i limiti di 3 app e 10
identificativi. I passaggi sono gli stessi.

**TrollStore (permanente, solo iOS meno recenti).**
[TrollStore](https://github.com/opa334/TrollStore) sfrutta un bug di iOS per
installare app che non scadono mai, senza Apple ID. Apple ha corretto il bug,
quindi funziona solo su iOS da 14.0 a 16.6.1, 16.7 RC e 17.0, e mai su 16.7.x o
su 17.0.1 e successivi. La duplicazione dello schermo richiede iOS 16, quindi
per l'app completa significa iOS da 16.0 a 16.6.1, 16.7 RC o 17.0. Installa
TrollStore con la guida di
[ios.cfw.guide](https://ios.cfw.guide/installing-trollstore), poi apri con esso
il `.ipa` di SmartZT. Non provato: la duplicazione dello schermo richiede che
l'app e la sua estensione di trasmissione condividano dati, e con TrollStore
potrebbe non funzionare.

Evita i servizi a pagamento di "certificati di firma": Apple li revoca spesso e
l'app smette di aprirsi senza preavviso.

### Duplicazione dello schermo su iOS

1. Collegati al Wi-Fi della moto dall'app Impostazioni di iOS (SmartZT ti
   mostra nome e password della rete), poi torna su SmartZT.
2. Nella scheda **Schermo**, avvia la duplicazione.
3. Nel pannello di trasmissione dello schermo di iOS, scegli **SmartZT** e
   tocca il pulsante per avviare la trasmissione.
4. Tieni il telefono sbloccato. Quando è bloccato, il cruscotto mostra
   un'immagine di "telefono bloccato". **Keep running when locked** (l'opzione
   è ancora in inglese nell'app) riproduce un audio impercettibile perché iOS
   tenga attiva la duplicazione; consuma più batteria.

## Prima di iniziare

Il controllo BLE (blocco/sblocco, sella, tappo del serbatoio, luce ambiente)
richiede una chiave di cifratura Zontes di 16 caratteri per autenticarsi con
il modulo PKE. Questa chiave **non è distribuita con l'app**: senza, il
controllo BLE non funziona.

## Stato

È un client ottenuto con il reverse engineering: i frame BLE, la crittografia
e l'API HTTP del DVR sono stati ricavati dall'app originale, non da
documentazione ufficiale. Possono esserci problemi con combinazioni di moto e
firmware meno comuni.

## Installazione

Questo repository non ospita il codice sorgente, solo versioni firmate.

- **Android:** scarica l'ultimo APK dalla pagina
  [Releases](https://github.com/drkbcn/SmartZT/releases) e installalo sopra la
  versione attuale; garage, impostazioni e registro dei rifornimenti vengono
  mantenuti. Le versioni contrassegnate come *Pre-release* sono beta e il
  controllo aggiornamenti dell'app non le propone.
- **iPhone e iPad:** vedi
  [Installazione su iPhone o iPad](#installazione-su-iphone-o-ipad-sideloading).

## Lingue

Inglese, spagnolo, italiano, portoghese, francese, tedesco, greco, bulgaro e
ucraino. (Greco, ucraino e bulgaro usano il font di sistema.)

## Ringraziamenti

Grazie a **crevi666** per aver testato CarPlay durante lo sviluppo.

## Avvertenza

Questo progetto non è affiliato, approvato né supportato da Zontes. Usalo a
tuo rischio.
