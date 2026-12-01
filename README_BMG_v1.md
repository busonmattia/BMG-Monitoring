# IMPORTANTE: PIN MODIFICATI NELLA VERSIONE 1.1.2

Prima di effettuare collegamenti aprire `README_CABLAGGIO_v1.1.2.md`. Il lettore microSD specificato richiede **5V**.

# BMG Monitoring — versione 1 (sviluppo / beta)

Firmware PlatformIO per ESP32-C3 Super Mini. Project basato sulla versione v0.7.1.

## Hardware / GPIO
- microSD: MISO GPIO4, MOSI GPIO3, SCK GPIO2 (pin di boot: attenzione), CS GPIO1. VCC 3V3 **solo su lettore compatibile con alimentazione a 3,3 V**.
- RS485 automatico: TXD modulo verso RX ESP GPIO5; RXD modulo verso TX ESP GPIO6. Nessun collegamento DE/RE.
- Il vecchio archivio `/ELEM` sulla SD viene migrato a `/BMG` al primo avvio, quando possibile. Verificare backup prima di aggiornare.

## Novità
- Brand BMG Monitoring v1 su firmware, pagina e log. Menu impostazioni accessibile dal nome impianto.
- Archivio SD sotto Impostazioni, accesso amministratore e scaricamento CSV con sessione.
- Esportazione JSON configurazione completa + certificati CA, inclusi segreti: NON condividere. Non comprende storico microSD o immagine.
- Upload foto immagine in LittleFS (JPEG, max 90KB) e visualizzazione pubblica in dashboard.
- Factory reset amministrativo con doppia conferma; cancella cartelle BMG/ELEM su SD, formatta LittleFS e reimposta password di default.
- Tema chiaro/scuro, personalizzazione widget persistente, monitor pubblico (`/?monitor=1`).
- Dati meter generale nella dashboard, se device_type è `meter`, `meter_general` o `consumption_meter`; rispettare il verso dei segni e l'effettivo significato della misura.
- Potenza teorica indicativa basata solo su kWp, altezza del sole e coefficiente configurabile; non è una previsione meteo o modello ingegneristico.
- Allarmi: selezione comunicazione, assenza potenza e cadute intermittenti; soglia altezza sole e fascia oraria. Possibili falsi allarmi per nuvole.

## WireGuard
L'interfaccia informa sulle opzioni ma **non è stato implementato un client WireGuard**: richiede integrazione e prove di routing su ESP32-C3. Preferibile usare WireGuard su router o gateway VPN.

## Installazione
Apri la cartella BMG_Monitoring in VS Code/PlatformIO, Build, Upload. Non cancellare flash per mantenere le impostazioni.
**Non compilato né testato su ESP32-C3 fisico.** Validazioni statiche eseguite; verificare e collaudare prima di uso produttivo.

## Revisione navigazione v1.0.1
- Inseriti nel pannello Impostazioni i pulsanti prima mancanti per **Personalizzazione dashboard**, **Archivio microSD**, **Backup/foto/ripristino** e **VPN/WireGuard**.
- Archivio SD raggiungibile da Impostazioni, con ritorno al pannello.
- Monitor pubblico: pulsante Schermo intero (richiede un clic per le regole del browser).
- **WireGuard client non implementato**: nessuna finta configurazione VPN viene salvata.
- Backup esportabile, ma funzione di importazione/ripristino backup non presente.
