<div align="center">

# BMG Monitoring

### Monitoraggio fotovoltaico locale, modulare e indipendente

**ESP32-C3 · Inverter multimarca · RS485 / Modbus TCP · microSD · Dashboard web · VPN · OTA**

[![Versione](https://img.shields.io/badge/versione-v1.1.7-126d67)](https://github.com/busonmattia/BMG-Monitoring/releases)
[![Hardware](https://img.shields.io/badge/hardware-ESP32--C3-314b71)](#hardware-e-collegamenti)
[![PlatformIO](https://img.shields.io/badge/build-PlatformIO-f58220)](#installazione-e-primo-avvio)
[![Stato](https://img.shields.io/badge/stato-BETA--collaudo-richiesto-c47a24)](#stato-del-progetto-e-limitazioni)

[Funzionalità](#funzionalità) · [Hardware](#hardware-e-collegamenti) · [Installazione](#installazione-e-primo-avvio) · [Configurazione](#configurazione-iniziale) · [OTA GitHub](#aggiornamenti-firmware-da-github-ota) · [Sicurezza](#sicurezza) · [Risoluzione problemi](#risoluzione-dei-problemi)

</div>

---

## Cos'è BMG Monitoring

**BMG Monitoring** è un progetto di monitoraggio per impianti fotovoltaici basato su **ESP32-C3 Super Mini**. Il dispositivo acquisisce le misure da inverter, contatori e altri apparati compatibili, le presenta in una dashboard web ospitata direttamente sul gateway e può registrare lo storico su una scheda **microSD**.

L'obiettivo è ottenere un sistema **multimarca, configurabile, economico e utilizzabile senza un portale cloud obbligatorio**, con possibilità di accedere alla rete dell'impianto tramite Wi-Fi e, sperimentalmente, WireGuard.

La dashboard è pensata per due utilizzi distinti: **vista cliente**, semplice e leggibile, e **amministrazione tecnica**, che include dispositivi, comunicazioni, archivio, allarmi e aggiornamenti.

> [!WARNING]
> **Software in sviluppo / beta.** La versione v1.1.7 non è stata validata con una campagna completa di test hardware, sicurezza e funzionamento continuativo. Non utilizzare il sistema come unica fonte di misura fiscale, sistema di protezione elettrica o sistema di allarme di sicurezza.

## Funzionalità

| Area | Funzioni disponibili o previste nella v1.1.7 | Note |
|---|---|---|
| **Dashboard locale** | Potenza FV, potenza installata, dispositivi online, bilancio energetico, grafico produzione/meter | Dati meter visibili solo se correttamente configurato |
| **Personalizzazione** | Tema chiaro/scuro, attivazione di pannelli, ordine dei riquadri tramite frecce o trascinamento desktop | Ordine salvabile e condiviso con i visitatori |
| **Monitor pubblico** | Vista semplificata `/?monitor=1` | Full screen del browser tramite comando/F11 |
| **Foto impianto** | Caricamento e visualizzazione JPEG | Limite nel firmware: circa 90 KB |
| **RS485** | Protocollo proprietario ABB / Power-One / FIMER Aurora; Modbus RTU configurabile | Convertitore half-duplex automatico |
| **TCP/LAN** | Modbus TCP configurabile, profili Huawei/SMA/SunSpec e letture tramite gateway | Compatibilità dipendente da modello e mappa registri |
| **Shelly** | Interrogazioni HTTP RPC per modelli supportati dal codice | Verificare modello e firmware del dispositivo |
| **microSD** | Storico CSV giornaliero e download tramite dashboard | Scheda FAT32; diagnostica e tentativi di riconnessione |
| **Allarmi** | Offline, assenza produzione, oscillazioni/intermittenza con fasce orarie e soglie | Algoritmi sperimentali; possibili falsi positivi |
| **Connettività** | Scansione Wi-Fi 2,4 GHz, recupero via AP, No-IP DDNS | No-IP non elimina il CGNAT |
| **WireGuard** | Client VPN configurabile | Non è presente un controllo affidabile dell'handshake; PiVPN da collaudare |
| **Cloud opzionale** | Pubblicazione MQTT/TLS verso ThingsBoard | Non necessaria per la dashboard locale |
| **Backup** | Esportazione della configurazione | Contiene credenziali; non comprende foto e storico SD |
| **Aggiornamenti OTA** | Verifica GitHub Releases, installazione immediata o programmata alle 02:00 | Richiede partizioni OTA e una release pubblicata |

## Architettura

```text
            IMPIANTO FOTOVOLTAICO
     ┌─────────────────────────────────────┐
     │ Inverter Aurora / dispositivi RTU   │
     │ Meter, inverter e gateway TCP/LAN   │
     └───────────┬───────────────┬─────────┘
                 │ RS485         │ Wi-Fi/LAN
                 ▼               ▼
              ┌───────────────────────────┐
              │ ESP32-C3 · BMG Monitoring │
              │ Dashboard web locale      │
              └────────┬──────────┬───────┘
                       │          │
                  SPI  │          │ Wi-Fi
                       ▼          ▼
                 ┌─────────┐  Router / rete locale
                 │ microSD │      ├─ Browser cliente
                 │ CSV     │      ├─ VPN WireGuard (beta)
                 └─────────┘      └─ ThingsBoard (opzionale)
```

La dashboard e le misure locali restano disponibili senza usare un database cloud, purché il dispositivo sia raggiungibile sulla rete locale. Per la consultazione remota occorrono una VPN o un'infrastruttura di accesso adeguata.

## Hardware e collegamenti

### Componenti principali

- **ESP32-C3 Super Mini**, con Wi-Fi 2,4 GHz e flash da 4 MB nel progetto attuale.
- **Convertitore UART TTL ↔ RS485**, half-duplex, a direzione automatica.
- **Lettore microSD SPI** con adattamento dei livelli logici e alimentazione dichiarata **4,5–5,5 V**.
- Scheda **microSD FAT32**; preferibile una versione *High Endurance* per impiego continuativo.
- Alimentatore stabile, cablaggio ordinato e protezioni elettriche adeguate all'ambiente.

### Lettore microSD — piedinatura v1.1.7

| Lettore SPI | ESP32-C3 Super Mini | Indicazione |
|---|---|---|
| `VCC` | **5V** | Per il lettore specifico con regolatore LDO 3,3 V |
| `GND` | `G` / GND | Massa comune |
| `SCK` | **GPIO 4** | Clock SPI |
| `MISO` | **GPIO 5** | Dati dalla SD verso ESP32 |
| `MOSI` | **GPIO 6** | Dati da ESP32 verso SD |
| `CS` | **GPIO 7** | Chip select |

> [!CAUTION]
> **Non alimentare a 3,3 V il lettore microSD specificato nel progetto**, perché la sua documentazione dichiara VCC = 4,5–5,5 V. Non applicare mai 5 V direttamente ai GPIO dell'ESP32-C3. Verificare che il modulo adattatore produca livelli logici compatibili con 3,3 V.

### Convertitore RS485 a direzione automatica

| Convertitore | ESP32-C3 | Funzione |
|---|---|---|
| `TXD` | **GPIO 0** | Uscita TTL del modulo → RX ESP32 |
| `RXD` | **GPIO 1** | Ingresso TTL del modulo ← TX ESP32 |
| `GND` | GND | Massa |
| `VCC` | Secondo scheda tecnica effettiva | Verificare tensione e livelli logici |
| `A / D+` | Bus RS485 inverter | Confermare la polarità nel manuale inverter |
| `B / D−` | Bus RS485 inverter | Confermare la polarità nel manuale inverter |

Il controllo di direzione **DE/RE non è collegato** al convertitore automatico. Il firmware/libreria Aurora utilizzano **GPIO 10 come uscita software non cablata**. I GPIO **2, 8 e 9** sono lasciati liberi per evitare interferenze con i pin di avvio (*strapping*); **18 e 19** restano riservati alla USB nativa.

> [!IMPORTANT]
> Il convertitore RS485 economico con protezioni TVS/ESD **non equivale a un'interfaccia galvanicamente isolata**. Su impianti fotovoltaici e linee lunghe usare un'interfaccia isolata e protezioni dimensionate correttamente. Verificare il collegamento del riferimento RS485 con la documentazione del costruttore.

## Software e struttura del repository

**Ambiente di sviluppo:** Visual Studio Code + PlatformIO, framework Arduino per ESP32.

```text
BMG-Monitoring/
├── .github/
│   └── workflows/
│       └── release.yml          # Build e pubblicazione GitHub Release
├── data/
│   └── index.html               # Dashboard HTML/JS di sviluppo
├── src/
│   ├── main.cpp                 # Firmware, protocolli, API, OTA
│   └── webui.h                  # Dashboard incorporata nel firmware
├── platformio.ini              # Ambiente esp32c3_supermini
├── partitions.csv              # Partizioni con due slot OTA
├── README.md                   # Questo documento
├── README_v1.1.7.md            # Note della versione
└── ...                         # Documentazione tecnica aggiuntiva
```

**Nota sull'interfaccia:** la pagina effettivamente servita dal firmware è incorporata in `src/webui.h`. Quando si modifica `data/index.html`, occorre **sincronizzare anche `src/webui.h`**, altrimenti le modifiche della pagina potrebbero non apparire sul dispositivo. Non è necessario caricare un'immagine del filesystem per installare la dashboard incorporata.

### Dipendenze principali

- `ArduinoJson` 6.x
- `PubSubClient`
- `ABB_Aurora_Solar_Inverter_Library` di xreef
- `EspSoftwareSerial`
- `WireGuard-ESP32`
- Librerie Arduino ESP32: `WiFi`, `WebServer`, `SD`, `SPI`, `LittleFS`, `HTTPClient`, `WiFiClientSecure`

Le dipendenze sono dichiarate in `platformio.ini`. **Git deve essere installato sul PC** perché la libreria Aurora viene recuperata da GitHub.

## Installazione e primo avvio

### 1. Preparazione

1. Installare [Visual Studio Code](https://code.visualstudio.com/), l'estensione [PlatformIO IDE](https://platformio.org/install/ide?install=vscode) e [Git](https://git-scm.com/downloads).
2. Clonare il repository:

   ```bash
   git clone https://github.com/busonmattia/BMG-Monitoring.git
   cd BMG-Monitoring
   ```

3. Aprire in VS Code la **cartella che contiene `platformio.ini`**.
4. Collegare l'ESP32-C3 tramite USB e selezionare la porta seriale corretta.

### 2. Compilazione e caricamento

Nel terminale PlatformIO:

```bash
pio run -e esp32c3_supermini
pio run -e esp32c3_supermini -t upload
pio device monitor -b 115200
```

In alternativa usare **Build → Upload → Serial Monitor** dall'interfaccia di VS Code.

> [!WARNING]
> **Migrazione da firmware precedenti alla v1.1.7:** la tabella delle partizioni passa da un singolo slot a due slot OTA. Il **primo aggiornamento deve essere caricato via USB**. È stata mantenuta la posizione LittleFS (`0x2D0000`), ma è comunque opportuno esportare la configurazione e copiare i file microSD prima di procedere. Non avviare un *Erase Flash* durante un aggiornamento ordinario.

### 3. Accesso

L'ESP32-C3 cerca di connettersi alla rete configurata. Se la connessione non riesce può attivare l'**Access Point di recupero** denominato `BMG-Monitoring-...`.

- Connettersi alla rete di recupero del dispositivo.
- Aprire **`http://192.168.4.1`**.
- Accedere all'area amministratore, impostare una **password forte** e configurare il Wi-Fi.
- Dopo la connessione al router, usare l'IP assegnato dal DHCP per raggiungere la dashboard.

La modalità di recupero AP **non deve essere considerata sicura per ambienti ostili**, perché nella versione attuale la rete di configurazione non dispone di una protezione Wi-Fi adeguata per uso industriale.

## Configurazione iniziale

### Impianto e dispositivi

Dal menu in alto a destra, premere il **nome dell'impianto → Impostazioni**. Configurare:

1. **Anagrafica:** nome, ubicazione, potenza installata (kWp), coordinate e fuso orario.
2. **Sezioni e moduli:** caratteristiche delle sezioni e configurazione del generatore FV.
3. **Dispositivi:** profilo, marca, modello, interfaccia, indirizzo/Unit ID, potenza nominale e registri.
4. **Meter generale:** configurare come dispositivo meter/consumi se disponibile; verificare il segno e la natura della misura.
5. **Dashboard:** scegliere pannelli visibili, tema, immagine impianto e ordine delle sezioni.
6. **Allarmi:** impostare fascia oraria, soglie e modalità di notifica.

Il firmware gestisce **fino a 24 dispositivi**, **12 sezioni** e **12 metriche aggiuntive per dispositivo** nella configurazione attuale. Le mappe Modbus non sono universali: verificare gli indirizzi di registro e le scale con la documentazione del modello effettivamente installato.

### Aurora PVI / ABB / FIMER — esempio

| Parametro | Valore iniziale |
|---|---|
| Profilo | ABB / Power-One Aurora oppure ABB / FIMER Aurora |
| Trasporto | RS485 |
| Velocità seriale | **19200 baud**, 8N1 |
| Indirizzo inverter | Quello realmente impostato sul display |
| Potenza nominale | Secondo modello (ad esempio PVI-12.5) |

Il protocollo **Aurora** non è Modbus RTU: selezionare il profilo specifico, non un profilo Modbus generico. Se l'inverter risulta offline verificare alimentazione, polarità A/B, indirizzo seriale e temporizzazione del convertitore automatico.

### Wi-Fi e accesso locale

- Solo **2,4 GHz**: ESP32-C3 non supporta Wi-Fi a 5 GHz.
- Usare preferibilmente **WPA2-Personal AES** e DHCP attivo in fase di prova.
- In **Impostazioni → Wi-Fi / No-IP** è disponibile la scansione delle reti visibili, con selezione SSID e inserimento password.
- Se la scansione fallisce, controllare il Serial Monitor e lo stato della modalità AP/STA; un router può usare WPA3, isolamento client o configurazioni che impediscono la connessione.
- **No-IP** risolve il nome DNS di un indirizzo IP pubblico, ma **non aggira il CGNAT** tipico delle SIM dati.

### microSD e storico

La microSD deve essere formattata **FAT32**. Il firmware scrive file **CSV giornalieri** nella cartella `/BMG` e permette di visualizzarne/scaricarne i contenuti da **Impostazioni → Archivio microSD**.

La registrazione periodica e i salvataggi su SD non trasformano la scheda in un archivio infallibile: adottare alimentazione stabile, una scheda High Endurance e backup periodici esterni. Scollegamenti durante la scrittura possono causare perdita o corruzione di dati.

### Dashboard e monitor pubblico

- **Dashboard principale:** generazione FV, meter quando disponibile, grafico e dispositivi.
- **Personalizzazione:** scegliere le sezioni, riordinarle e salvare l'ordine per gli utenti.
- **Tema chiaro/scuro:** configurazione predefinita e preferenza browser.
- **Monitor pubblico:** `http://IP_DEL_DISPOSITIVO/?monitor=1`; per lo schermo intero utilizzare il comando del browser o F11.
- **Stima potenza teorica:** modello **semplificato** basato su geometria solare e parametri configurati; non rappresenta una previsione meteorologica o una garanzia prestazionale.

### WireGuard e PiVPN (funzione sperimentale)

Il firmware include un **client WireGuard** per collegarsi, ad esempio, a un server **PiVPN su Raspberry Pi in azienda**.

Workflow generale:

1. Sul Raspberry con PiVPN creare un nuovo peer, ad esempio `BMG-Monitoring`, tramite `pivpn -a` (o il comando disponibile nella propria installazione).
2. Recuperare dal `.conf` del peer: **IP VPN assegnato, chiave privata client, chiave pubblica server, endpoint e porta UDP**.
3. Configurare gli stessi dati in **Impostazioni → VPN / WireGuard**.
4. Controllare dal Raspberry il peer con `sudo wg show` e verificare **un handshake recente**.
5. Verificare instradamento/firewall dalla LAN aziendale verso la subnet WireGuard e tentare la dashboard all'IP VPN autorizzato.

> [!IMPORTANT]
> **Limiti attuali:** l'indirizzo VPN mostrato dalla dashboard è quello **configurato**, non un indirizzo assegnato automaticamente. Il codice non verifica autonomamente l'handshake, non importa un file `.conf` completo e **non supporta esplicitamente `PresharedKey`**. Se PiVPN genera una PSK, il peer e il firmware devono essere configurati in modo compatibile. Le chiavi private non vanno mai pubblicate nel repository o in screenshot.

### ThingsBoard (opzionale)

È possibile configurare l'invio MQTT/TLS verso un'istanza ThingsBoard supportata, per disporre di un ulteriore livello di visualizzazione remota. La dashboard locale e l'archivio SD non dipendono da questa funzione. Verificare host, token, certificato CA e disponibilità del servizio.

## Aggiornamenti firmware da GitHub (OTA)

BMG Monitoring v1.1.7 introduce il controllo delle **GitHub Releases** del repository:

**[github.com/busonmattia/BMG-Monitoring](https://github.com/busonmattia/BMG-Monitoring)**

In **Impostazioni → Sistema → Update Firmware** è prevista la procedura:

1. **Verifica nuova versione:** richiama l'ultima release pubblicata su GitHub.
2. **Aggiorna subito:** se la versione è più recente e contiene gli asset corretti, avvia l'aggiornamento.
3. **Programma alle 02:00:** tenta l'installazione nella successiva finestra notturna, secondo l'orario locale dell'ESP32 e con orologio NTP valido.
4. **Annulla:** rimuove la richiesta di aggiornamento programmato.

### Pubblicare una nuova release

Il repository include `.github/workflows/release.yml`, che compila il firmware quando viene pubblicato un tag `v*` e crea una release con:

- `firmware.bin` — immagine compilata.
- `firmware.sha256` — checksum SHA-256 dell'immagine.

Esempio per pubblicare la versione **v1.1.8**, *dopo averla effettivamente sviluppata, compilata e testata*:

```bash
# Aggiornare PRIMA BMG_RELEASE in src/main.cpp e il numero versione nella UI.
git add .
git commit -m "Release v1.1.8"
git push origin main

git tag v1.1.8
git push origin v1.1.8
```

Controllare la sezione **Actions** e quindi **Releases** del repository; verificare che entrambi gli asset siano presenti. L'ESP32 deve avere connettività Internet e poter raggiungere GitHub tramite HTTPS.

> [!CAUTION]
> Il checksum SHA-256 controlla l'**integrità** del file scaricato, ma **non è una firma digitale indipendente** del produttore: se un account o una release GitHub fosse compromessa, anche il checksum potrebbe essere sostituito. Per utilizzi commerciali è opportuno aggiungere in futuro **firmware firmati**, distribuzione delle chiavi e verifica della versione installata dopo il riavvio.

### Partizioni OTA della v1.1.7

```csv
# Tipo         Offset       Dimensione
nvs            0x9000       0x5000
otadata        0xE000       0x2000
app0           0x10000      0x160000
app1           0x170000     0x160000
LittleFS       0x2D0000    0x130000
```

Ogni slot firmware è di **0x160000 byte (circa 1,375 MiB)**. L'immagine prodotta deve rientrare nello spazio disponibile. La tabella effettiva è in `partitions.csv` e va mantenuta coerente con `platformio.ini`.

> [!WARNING]
> **Prima installazione OTA:** caricare v1.1.7 tramite **USB**. Le installazioni provenienti dalle vecchie partizioni non possono creare gli slot OTA tramite un semplice aggiornamento remoto. Non aggiornare impianti remoti prima di aver collaudato download, verifica checksum, installazione, riavvio e capacità di recupero da errore.

## Sicurezza

Il sistema è un prototipo di gateway **IoT**: proteggerlo come qualsiasi apparato con accesso alla rete di impianto.

- **Non pubblicare su Internet la porta HTTP** della dashboard dell'ESP32. Per accesso remoto preferire VPN ben configurate e firewall.
- Impostare una **password amministratore robusta** e conservarla in un password manager.
- L'**AP di recupero** della versione attuale è da trattare come modalità di manutenzione: non lasciarlo accessibile in modo non protetto in siti esposti.
- I **backup di configurazione** possono contenere password, token MQTT, certificati e chiavi WireGuard. **Non caricarli su GitHub**, nemmeno in repository privati, senza valutare prima il rischio.
- Il firmware salva configurazioni e chiavi in **LittleFS non cifrato**: l'accesso fisico alla scheda richiede adeguate precauzioni.
- Il ripristino di fabbrica è **distruttivo** e può cancellare dati della microSD appartenenti al progetto.
- Le misure e gli allarmi non sostituiscono sistemi certificati di misura, protezione o supervisione di sicurezza.

### File da non pubblicare

Evitare di includere nel repository configurazioni reali con credenziali, chiavi private WireGuard, token ThingsBoard, password SMTP, certificati privati, backup completi, file `.env` o storici personali dei clienti.

Un esempio minimale di `.gitignore` per escludere file di build e dati locali:

```gitignore
.pio/
.vscode/
*.log
*.bak
*.key
*.pem
.env
.env.*
config-*.json
backup-*.json
```

Valutare eventuali eccezioni soltanto per certificati pubblici e file di esempio espressamente destinati alla distribuzione.

## Risoluzione dei problemi

| Problema | Controlli consigliati |
|---|---|
| ESP32 torna alla rete di configurazione | Wi-Fi 2,4 GHz, WPA2, DHCP, credenziali, `Serial Monitor` a 115200 |
| Ricerca reti non parte | Verificare accesso amministratore, modalità AP/STA e diagnostica della v1.1.6+ |
| microSD non riconosciuta | **VCC 5 V per il lettore utilizzato**, GPIO 4/5/6/7, FAT32, collegamenti e log `[BMG SD]` |
| Aurora PVI offline | Indirizzo inverter, **19200 baud**, polarità A/B, convertitore RS485 e segnale di risposta |
| Huawei Modbus TCP offline | IP, porta 502, Unit ID, abilitazione Modbus, indirizzi registri e diagnostica |
| Dashboard non aggiornata | Ricaricare il browser (`Ctrl + F5`), verificare versione incorporata in `webui.h` |
| WireGuard avviato ma non raggiungibile | `sudo wg show`, handshake, AllowedIPs, routing e firewall PiVPN |
| OTA non trova release | Verificare repository pubblico, release pubblicata, tag maggiore, `firmware.bin` e `firmware.sha256` |
| OTA fallisce | Wi-Fi, NTP, TLS, integrità SHA-256, dimensioni immagine e partizioni |

Per problemi di compilazione condividere l'**errore completo PlatformIO**; per problemi di funzionamento inviare il **log seriale**, omettendo password e chiavi.

## Stato del progetto e limitazioni

**Versione documentata:** `v1.1.7` — **beta**.

Funzioni ancora da validare prima di un impiego esteso su impianti reali:

- Robustezza della comunicazione RS485 con il convertitore a direzione automatica e più inverter.
- Compatibilità dei registri Modbus specifici per modello/firmware.
- Scansione e riconnessione Wi-Fi in tutte le combinazioni di router.
- Accesso HTTP attraverso il tunnel WireGuard/PiVPN e corretta gestione del routing.
- Registrazione microSD in funzionamento continuativo e comportamento dopo mancanza di alimentazione.
- Aggiornamento OTA completo, controllo integrità, boot e recupero dopo errori.
- Affidabilità delle regole di allarme e della potenza teorica stimata.
- Hardening della sicurezza, dell'autenticazione e dell'AP di recupero.

## Roadmap indicativa

- [ ] Collaudo end-to-end con ABB/Power-One Aurora PVI e Huawei SUN2000.
- [ ] Diagnostica dettagliata delle risposte e dei timeout per dispositivo.
- [ ] Stato WireGuard basato su handshake realmente verificato e gestione PSK.
- [ ] Aggiornamenti OTA con autenticità crittografica del firmware e rollback verificato.
- [ ] Miglioramento del modello di produzione teorica usando meteo, inclinazione, azimut e temperatura.
- [ ] Dashboard personalizzabile anche per dimensione e posizionamento libero dei singoli widget.
- [ ] Test di durata, recupero dopo blackout e documentazione di installazione industriale.

## Contributi e segnalazioni

Segnalazioni di bug e proposte tecniche sono benvenute tramite le **[Issues di GitHub](https://github.com/busonmattia/BMG-Monitoring/issues)**. Allegare versione firmware, modello hardware, descrizione riproducibile, log anonimizzati e indicazione delle prove effettuate.

## Licenze e attribuzioni

Il progetto utilizza librerie di terze parti, soggette alle **rispettive licenze**. Consultare i repository delle dipendenze indicati in `platformio.ini` prima della redistribuzione.

**Licenza del codice BMG Monitoring:** da definire dal proprietario del repository. Non si presume una licenza open source in assenza di un file `LICENSE` esplicito.

---

<div align="center">

**BMG Monitoring** · Monitoraggio fotovoltaico locale su ESP32-C3  
[Repository](https://github.com/busonmattia/BMG-Monitoring) · [Release](https://github.com/busonmattia/BMG-Monitoring/releases) · [Issues](https://github.com/busonmattia/BMG-Monitoring/issues)

</div>
