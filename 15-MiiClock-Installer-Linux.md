# MiiClock Installer Linux — installazione guidata X04G

Questa pagina riguarda **Installer 1.5.2**, firmware **0.1.20 (032)** e launcher
**0.26.5 / versionCode 58**. Le guide RC1/RC2 restano documentazione delle
rispettive versioni: non mescolare archivi, manifest o firme di release diverse.

[Riepilogo della RC e download dei tre componenti](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/blob/main/RELEASE-CANDIDATE.md).
Il README interno allo ZIP032 è una nota storica conservata insieme al bundle
firmato: i richiami a installerRC1 e divieto assoluto di factory reset non sono
la procedura corrente. Per la prima installazione pulita seguire questa guida:
backup personale, sblocco verificato e reset manuale **dopo** il flash completo.
Non alterare chiavi AVB o ribloccare il bootloader. Un aggiornamento del solo APK
non richiede reset. I file firmati non sono stati sostituiti per correggere il testo.

## Prima di iniziare

- Solo **Xiaomi Mi Smart Clock X04G**, product `mico_x04g`. Non LX04.
- PC fisico Linux x86_64, glibc ≥ 2.39, systemd ≥ 249 attivo, desktop con
  Polkit/D-Bus e account amministratore. Il pacchetto `.deb` è per sistemi
  Debian/Ubuntu compatibili; Ubuntu 24.04 LTS richiede le dipendenze aggiornate.
  VM, WSL e container non sono supportati per le operazioni USB.
- Cavo **dati** affidabile, stessa porta USB durante la sessione, alimentazione
  stabile. Non aprire altri strumenti ADB/Fastboot/MTKClient in parallelo.
- Almeno 32 GiB liberi se cartella personale e staging sono sullo stesso disco;
  altrimenti 20 GiB sul sistema e 12 GiB sul disco backup. Cartella persistente
  con permessi POSIX, ext4 consigliato. Non FAT/exFAT.

**Rischi:** sblocco e scritture fisiche non sono a rischio zero. La prima
installazione pulita comporta un **reset obbligatorio dopo il flash**, con
perdita di account, Wi-Fi, configurazioni e dati. MiiClock usa bootloader
sbloccato, ADB USB root e SELinux Permissive; ADB TCP resta disabilitato.
Non installare se questi compromessi non sono accettabili.

La revisione Installer 1.5.2 è distribuita **per tester**: ha verifiche software,
ma non un nuovo collaudo fisico completo. Il proprietario non dispone di altri
esemplari stock e ha rinviato questa prova ai tester. Le precedenti installazioni
riuscite non garantiscono il funzionamento su ogni X04G, soprattutto il recupero.

## 1. Scaricare e installare il programma

1. Aprire la [release Installer 1.5.2](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/tag/installer-v1.5.2).
2. Scaricare `miiclock-installer-1.5.2-amd64.deb`. Manifest firmato, checksum,
   guide e sorgenti delle dipendenze sono asset separati della medesima release.
3. Aprire il DEB nel gestore pacchetti e scegliere **Installa**. Se il programma
   è già presente, scegliere **Aggiorna**, senza disinstallare. Prima chiudere
   la GUI e lasciare terminare eventuali operazioni. Sessioni e backup si conservano.
4. Avviare **MiiClock Installer** dal menu applicazioni come utente normale.
   Non avviarlo come root. Le autorizzazioni amministrative sono richieste
   nella finestra Polkit del sistema, non raccolte dal programma.
5. Scegliere Italiano, English, Français, Deutsch o Español in alto a destra.
   Sidebar e sezioni sono sempre consultabili; i prerequisiti bloccano solo le azioni.

Non occorre installare Python, pip, MTKClient o Android tools manualmente:
runtime, ambiente privato e strumenti sono inclusi. Il gestore pacchetti può
richiedere Internet per le librerie desktop del sistema. Il firmware non è nel DEB.

## 2. PC e dispositivo

1. **1.1:** eseguire il controllo PC. Un requisito rosso va risolto, non ignorato.
2. **1.2:** scegliere una cartella personale nuova per questo Clock. Vengono
   create `backup`, `firmware` e `log`. Non vengono cercati o importati vecchi dump.
3. **1.3a:** autorizzare e collegare il worker mediante Polkit.
4. Per il test Fastboot, scollegare il Clock; tenere premuti **VOL+ e VOL−**
   e ricollegare. Alla schermata **No command** rilasciare i volumi. Tenere
   **Mute**, premere/rilasciare brevemente **VOL+**, poi rilasciare Mute.
   Nel menu Recovery usare i volumi per spostarsi e Mute per confermare.
5. Scegliere **Reboot to bootloader**, non **Enter fastboot**. La scritta
   **FASTBOOT mode** è normale, ma da sola non dimostra una connessione funzionante.
6. **1.3b:** eseguire il test obbligatorio del Clock. Modello, protocollo,
   identità e geometria devono risultare conformi.
7. **1.4:** sospendere temporaneamente ModemManager solo se necessario.
   L'installer ne gestisce il ripristino; non lo disabilita permanentemente.

## 3. Backup personale

1. Scollegare il Clock e premere **2.0 Collegamento BROM**.
2. Quando il terminale indica **PRONTO**, ricollegare alla stessa porta tenendo
   **VOL+**. Attendere la conferma del collegamento e dell'identità.
3. Premere **2.1–2.4 Avvia i quattro dump automatici**. Full-flash, boot1,
   boot2 e partizioni procedono in sequenza, senza scollegare. Il full-flash
   può richiedere decine di minuti: seguire percentuali reali e messaggi.
4. Per il preloader, scollegare, premere **2.5a**, ricollegare con VOL+ quando
   richiesto e attendere la connessione. Premere **2.5b** entro cinque minuti.
5. Premere **2.6 Verifica integralmente il backup** e attendere l'esito finale
   verde. Il 100% di un singolo file non equivale al successo dell'intera fase.

Le copie personali sono esportate automaticamente sotto `backup`. Conservare
la cartella completa, manifest e checksum; una seconda copia è consigliata.
Il backup contiene dati privati: **non pubblicarlo**. Il file di un altro Clock
non è un backup valido per il proprio dispositivo.

## 4. Sblocco

1. Se già sbloccato, seguire il percorso di verifica senza ripetere lo sblocco.
2. Altrimenti scollegare, premere **3.0**, attendere PRONTO e riconnettere con
   VOL+. Il backup deve essere già verificato in 2.6.
3. **3.1:** confermare lo sblocco della sola `seccfg`. Non vengono installate
   immagini o cancellate partizioni in questo passaggio.
4. **3.2** serve solo se è stata interrotta la rilettura di `seccfg`; non è
   un secondo sblocco obbligatorio.
5. Entrare in Recovery → **Reboot to bootloader** e premere **3.3**. Occorre
   `unlocked: yes` sullo stesso Clock. Una scritta generica di successo non basta.

## 5. Firmware 032: scaricare, verificare e installare

1. Nella sezione **Flash firmware**, usare **4.1** per scaricare il tag esplicito
   [firmware-v0.1.20](https://github.com/TheWhiteWolf1985/Custom-Mii-Clock/releases/tag/firmware-v0.1.20).
   Nessun fallback a latest, RC1 o release del solo APK.
2. In alternativa scaricare dalla stessa release **tutti e tre** i file:
   `miiclock-x04g-firmware-0.1.20.zip`, `firmware-manifest.json`,
   `firmware-manifest.sig`. Con **4.2** selezionarli insieme, in qualsiasi ordine.
3. **4.3:** attendere la verifica del candidato. Firma, hash, dimensioni,
   metadata LP e catena AVB devono risultare conformi. GitHub è solo il
   trasporto: la firma MiiClock determina l'autenticità del manifest.
4. Con il Clock in Recovery → **Reboot to bootloader**, premere **4.4 Installa**.
   Leggere la conferma, compreso il reset successivo obbligatorio e la perdita
   dei dati. Non ci sono parole d'ordine da digitare né un consenso separato.
5. Attendere tutte le sette scritture nell'ordine controllato: `boot`, `recovery`,
   `dtbo`, `vbmeta_vendor`, `vbmeta_system`, `super`, `vbmeta` ultima.
   Non staccare il cavo o l'alimentazione.
6. Solo dopo tutte le scritture riuscite, usare **4.5 Riavvia da bootloader**.

## 6. Reset e controllo finale

1. Aprire **4.6 Istruzioni reset obbligatorio**. Il pulsante non cancella dati:
   il reset si esegue manualmente nella Recovery del Clock, **dopo il flash**.
2. Se appare **Can't load Android system**, scegliere **Factory data reset**
   e confermare. Altrimenti entrare in Recovery con la sequenza descritta sopra
   e scegliere **Wipe data/factory reset**.
3. Attendere **Data wipe complete**, poi **Reboot system now**. Un reset lento
   non va ripetuto automaticamente: non interrompere l'alimentazione.
4. Completare la configurazione Google/Home sul Clock con i propri dati.
   L'installer non raccoglie password Google, Wi-Fi o Home Assistant.
   Può comparire il selettore HOME (osservato sul terzo Clock): se necessario
   scegliere MiiClock e Sempre/Always. Non rifare reset per questa sola UI.
5. Premere **4.7 Controllo avvio e immagini**. Vengono verificati prima il reset
   effettivo e l'identità, poi Android, firmware032, launcher58 integrato,
   HOME, root USB e immagini. Setup incompleto non diventa un falso PASS.
6. Se viene richiesto di completare Google, farlo e ripetere **4.7**, non il reset.
   Non è previsto un secondo riavvio obbligatorio nel percorso guidato.
7. Verificare manualmente touch, Wi-Fi, Assistant, audio, sveglie e schermate.

## Errori, log e recupero

- Fermarsi su un errore. Dopo una scrittura fallita **non riavviare** e non
  improvvisare erase, format, exploit o loader diversi.
- Il menu **Recupero** è opzionale, non un prerequisito al flash. Ripristina
  solo le sette partizioni firmware dal backup del medesimo dispositivo,
  tramite Fastboot o BROM con rilettura. Non ripristina tutta la memoria,
  non esegue relock e non garantisce il recupero dei dati cifrati.
- Chiusura GUI durante un comando: il worker conclude soltanto quel comando,
  poi si ferma al checkpoint. Riaprire per consultare lo stato. Una scrittura
  incerta richiede recupero esplicito, non ripresa automatica.
- **Apri cartella dei log** apre `log` nella cartella scelta. Salvare il report
  redatto e leggerlo prima di condividerlo. Non allegare dump, account, seriali,
  MAC, password o token alle segnalazioni pubbliche.
- OTA aggiorna solo il launcher APK: non equivale al flash firmware e non
  richiede il reset pulito dell'installer.

[Home Wiki](Home) · [Flash e recovery](10-Flash-Recovery-e-Quality-Gates)
· [OTA APK](08-OTA-e-Distribuzione-APK)
