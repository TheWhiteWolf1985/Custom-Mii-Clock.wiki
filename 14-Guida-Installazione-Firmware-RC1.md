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
sudo apt install --yes android-sdk-platform-tools openssl unzip
fastboot --version
adb --version
```

Gli ultimi due comandi devono stampare una versione. Se `fastboot` o `adb` non vengono trovati, fermarsi e correggere l'installazione prima di collegare il Clock in bootloader.

## 2. Scaricare esattamente gli asset della RC1

Aprire la [release MiiClock 1.0.0-RC1 — X04G](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/tag/v1.0.0-RC1). Creare una cartella locale dedicata e scaricare al suo interno i quattro asset seguenti:

1. `miiclock-x04g-firmware-1.0.0-RC1.zip`
2. `miiclock-x04g-firmware-1.0.0-RC1-SHA256SUMS.txt`
3. `firmware-manifest.json`
4. `firmware-manifest.sig`

Scaricare inoltre la [chiave pubblica del manifest](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/blob/main/keys/miiclock-ota-manifest-v1-public.pem) dal repository e salvarla nella stessa cartella con questo nome:

```text
miiclock-ota-manifest-v1-public.pem
```

Non scaricare immagini singole da fonti diverse, dump community, asset di LX04 o file con nome simile provenienti da altre release.

## 3. Verificare download e manifest

Nel terminale, entrare nella cartella che contiene i cinque file scaricati e verificare prima i checksum:

```bash
sha256sum -c miiclock-x04g-firmware-1.0.0-RC1-SHA256SUMS.txt
```

Ogni riga deve terminare con `OK`. Poi verificare la firma del manifest:

```bash
openssl dgst -sha256 \
  -verify miiclock-ota-manifest-v1-public.pem \
  -signature firmware-manifest.sig firmware-manifest.json
```

Il risultato deve essere `Verified OK`. Qualunque checksum o firma non valida è una **stop condition**: cancellare il download e ripartire dalla pagina Release, senza flashare nulla.

## 4. Estrarre il bundle firmware

Dalla stessa cartella, creare una directory pulita ed estrarre il bundle:

```bash
mkdir -p firmware-rc1
unzip -q miiclock-x04g-firmware-1.0.0-RC1.zip -d firmware-rc1
cd firmware-rc1
```

La directory estratta deve contenere `images/` con le immagini indicate nei comandi sotto. Non rinominare, non sostituire e non modificare le immagini.

## 5. Entrare nel bootloader nel modo corretto

1. Sul Clock aprire **Recovery**.
2. Selezionare **Reboot to bootloader**. Il solo menu Fastboot di Recovery non è sufficiente sul modello X04G.
3. Collegare il cavo USB dati al PC.
4. Dal terminale eseguire per tre volte:

```bash
sudo fastboot getvar product
```

Proseguire soltanto se tutte e tre le risposte contengono:

```text
product: mico_x04g
```

`fastboot devices` oppure il solo VID/PID USB Google non costituiscono una verifica sufficiente. Se `getvar` si blocca, non forzare il flash: tornare in Recovery e ripetere **Reboot to bootloader**.

## 6. Flash del firmware RC1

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

## 7. Primo avvio e controlli essenziali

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
