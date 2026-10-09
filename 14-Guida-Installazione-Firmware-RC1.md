# Guida di installazione firmware — MiiClock 1.0.0-RC1

> [!warning]
> Questa guida è destinata **esclusivamente** a Xiaomi Mi Smart Clock **X04G**. Non usare il firmware su LX04, altri smart display Xiaomi o dispositivi differenti. Il flash modifica partizioni Android: interrompere la procedura se una verifica non coincide con quanto indicato qui.

Questa pagina descrive la prima installazione del firmware **MiiClock 1.0.0-RC1**, composto da firmware `0.1.16 (028)` e launcher `0.25.2` (versionCode `51`). Il pacchetto integra già il launcher: l'APK separato serve agli aggiornamenti OTA successivi e **non** è necessario per il primo flash.

## Prima di iniziare

Occorrono:

- un Clock X04G funzionante e alimentato stabilmente;
- un cavo USB dati affidabile collegato direttamente al PC;
- un PC Linux Debian/Ubuntu/Xubuntu con accesso `sudo` e Internet solo per il download iniziale;
- almeno 20 minuti senza scollegare il Clock durante il flash o il primo avvio;
- un piano di rollback personale e, se disponibili, backup delle immagini del proprio dispositivo.

Non sono previsti wipe, factory reset, `fastboot erase`, `fastboot format`, bypass AVB o scritture a `userdata`, `metadata`, preloader o bootloader.

## 1. Preparare il PC Linux

Aprire il terminale e installare gli strumenti necessari:

```bash
sudo apt update
sudo apt install --yes git curl android-sdk-platform-tools openssl unzip
fastboot --version
adb --version
```

Gli ultimi due comandi devono stampare una versione. Se `fastboot` o `adb` non vengono trovati, fermarsi e correggere l'installazione prima di collegare il Clock in bootloader.

## 2. Clonare il repository ufficiale

Il clone contiene la documentazione, le chiavi pubbliche e i riferimenti ufficiali. Le immagini firmware, deliberatamente, non sono nel repository Git: sono asset firmati della Release e verranno scaricati nel passo successivo.

Nel terminale eseguire:

```bash
cd ~/Downloads
git clone --depth 1 --branch main \
  https://github.com/TheWhiteWolf1985/Custom-Mii-Clock.git
cd Custom-Mii-Clock
mkdir -p release/1.0.0-RC1
cp keys/miiclock-ota-manifest-v1-public.pem release/1.0.0-RC1/
cd release/1.0.0-RC1
```

La chiave pubblica necessaria alla verifica ora è già nella cartella di lavoro. Il comando deve terminare senza errori e `ls` deve mostrare `miiclock-ota-manifest-v1-public.pem`.

## 3. Scaricare gli asset firmati della Release

Dalla cartella `release/1.0.0-RC1` appena creata, eseguire questo unico comando:

```bash
curl --fail --location --remote-name \
  https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/download/v1.0.0-RC1/miiclock-x04g-firmware-1.0.0-RC1.zip \
  https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/download/v1.0.0-RC1/miiclock-x04g-firmware-1.0.0-RC1-SHA256SUMS.txt \
  https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/download/v1.0.0-RC1/firmware-manifest.json \
  https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/download/v1.0.0-RC1/firmware-manifest.sig
```

Il comando deve scaricare esattamente questi quattro asset:

1. `miiclock-x04g-firmware-1.0.0-RC1.zip`
2. `miiclock-x04g-firmware-1.0.0-RC1-SHA256SUMS.txt`
3. `firmware-manifest.json`
4. `firmware-manifest.sig`

Non usare immagini singole da fonti diverse, dump community, asset di LX04 o file con nome simile provenienti da altre release.

## 4. Verificare download e manifest

Restando nella stessa cartella, verificare prima i checksum:

```bash
sha256sum -c miiclock-x04g-firmware-1.0.0-RC1-SHA256SUMS.txt
```

Ogni riga deve terminare con `OK`. Poi verificare la firma del manifest:

```bash
openssl dgst -sha256 \
  -verify miiclock-ota-manifest-v1-public.pem \
  -signature firmware-manifest.sig firmware-manifest.json
```

Il risultato deve essere `Verified OK`. Qualunque checksum o firma non valida è una **stop condition**: non flashare nulla; creare una nuova cartella di lavoro e ripetere il clone e il download.

## 5. Estrarre il bundle firmware

Dalla stessa cartella, creare una directory pulita ed estrarre il bundle:

```bash
mkdir -p firmware-rc1
unzip -q miiclock-x04g-firmware-1.0.0-RC1.zip -d firmware-rc1
cd firmware-rc1
```

La directory estratta deve contenere `images/` con le immagini indicate nei comandi sotto. Non rinominare, non sostituire e non modificare le immagini.

## 6. Entrare in Recovery e poi nel bootloader

Questa sequenza usa i tre tasti fisici del Clock: **VOL+**, **VOL−** e **Mute**. Sullo X04G la schermata iniziale di Recovery mostra esattamente la scritta inglese **`No command`**: non è un errore né un brick.

### 6.1 Aprire Android Recovery da Clock spento

1. Spegnere completamente il Clock; se non è disponibile un normale arresto, scollegare il cavo di alimentazione/USB e attendere che lo schermo sia nero.
2. Tenere premuti **contemporaneamente VOL+ e VOL−**.
3. Continuando a tenere entrambi i tasti premuti, ricollegare l'alimentazione e il cavo USB dati al PC.
4. Attendere la schermata nera con l'icona Android e la scritta **`No command`**, poi rilasciare **VOL+ e VOL−**.
5. Premere e tenere premuto **Mute**; mentre Mute è premuto, premere e rilasciare subito **VOL+**.
6. Rilasciare Mute: deve apparire il menu **Android Recovery**.

> [!important]
> Per aprire il menu da `No command` si usa **Mute + VOL+**. **VOL− non apre Recovery**: viene usato dopo, per spostare la selezione nel menu. Se il Clock riparte normalmente o resta su `No command`, scollegare l'alimentazione, attendere lo schermo nero e ripetere la sequenza senza tenere i pulsanti oltre il necessario.

### 6.2 Selezionare il bootloader realmente utilizzabile

1. Nel menu Android Recovery usare **VOL+** e **VOL−** per spostare l'evidenziazione.
2. Evidenziare **Reboot to bootloader**.
3. Premere **Mute** una volta per confermare.
4. Attendere la schermata di bootloader/fastboot e lasciare il Clock collegato al PC.

Non fermarsi a un generico menu Fastboot: sullo X04G il percorso affidabile è sempre **Recovery → Reboot to bootloader**. Solo dopo questo passaggio si verifica Fastboot dal terminale.

### 6.3 Verificare il device dal PC

Dal terminale eseguire per tre volte:

```bash
sudo fastboot getvar product
```

Proseguire soltanto se tutte e tre le risposte contengono:

```text
product: mico_x04g
```

`fastboot devices` oppure il solo VID/PID USB Google non costituiscono una verifica sufficiente. Se `getvar` si blocca, non forzare il flash: tornare in Recovery e ripetere **Reboot to bootloader**.

## 7. Flash del firmware RC1

Restando nella cartella estratta del bundle, eseguire i comandi **uno alla volta**, aspettando `OKAY` al termine di ogni riga:

```bash
sudo fastboot flash boot images/boot.img
sudo fastboot flash recovery images/recovery.img
sudo fastboot flash dtbo images/dtbo.img
sudo fastboot flash vbmeta_vendor images/vbmeta_vendor.img
sudo fastboot flash vbmeta_system images/vbmeta_system.img
sudo fastboot flash super images/super.sparse.img
sudo fastboot flash vbmeta images/vbmeta.img
sudo fastboot reboot
```

`vbmeta` deve essere sempre l'ultima immagine scritta, immediatamente prima del riavvio. Se un comando restituisce un errore oppure non termina con `OKAY`:

1. non eseguire il comando successivo;
2. non riavviare il Clock;
3. non usare `erase`, `format` o flag che disabilitano AVB;
4. applicare solo un rollback verificato per il proprio dispositivo o chiedere assistenza con l'output completo del comando fallito.

## 8. Primo avvio e controlli essenziali

Il primo avvio può richiedere fino a dieci minuti. Non scollegare o togliere alimentazione durante questo tempo.

Quando Android è avviato:

1. completare normalmente l'eventuale Setup Wizard Google;
2. se Android chiede il launcher predefinito, selezionare **MiiClock** e scegliere **Sempre**;
3. verificare la Home MiiClock e aprire Impostazioni, Calendario, Meteo e Sveglie;
4. se il PC è autorizzato, eseguire `adb devices -l` e verificare che il Clock sia in stato `device`;
5. effettuare un secondo riavvio normale per confermare che MiiClock ritorni come Home.

L'aggiornamento ordinario successivo del solo launcher viene gestito in **Impostazioni → Aggiornamenti** tramite OTA. Non riflashare il firmware per un update APK, salvo che una futura release indichi espressamente un nuovo bundle firmware.

## Se qualcosa non funziona

Non fare un factory reset come tentativo generico di riparazione. Non usare immagini di release diverse e non usare un dump community come rollback. Per arrestare in sicurezza e individuare la procedura corretta, consultare [Flash, recovery e quality gate](10-Flash-Recovery-e-Quality-Gates) e [Fonti e prove RC1](13-Fonti-e-Prove-RC1).

## Collegamenti

[Home](Home) · [Indice Wiki](00-Indice-Wiki) · [Verifica release](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/blob/main/VERIFY_RELEASE.md) · [Recovery X04G](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/blob/main/RECOVERY_X04G.md) · [Aggiornamento OTA APK](08-OTA-e-Distribuzione-APK)
