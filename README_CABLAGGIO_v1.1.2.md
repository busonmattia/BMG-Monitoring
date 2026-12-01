# BMG Monitoring v1.1.2 — cablaggio rivisto ESP32-C3 Super Mini

## Componenti effettivi
- ESP32-C3 Super Mini.
- Lettore microSD SPI a 6 pin, con regolatore LDO 3.3 V e adattatore livelli, **alimentazione VCC dichiarata 4.5–5.5 V**.
- Convertitore TTL-RS485 con controllo automatico direzione (TXD, RXD, VCC, GND). **Tensione VCC del convertitore da confermare sul modulo effettivo**.

## Lettore microSD (alimentazione 5 V)

| Modulo SPI | ESP32-C3 Super Mini |
|---|---|
| VCC | 5V (alimentazione 5 V corretta per questo lettore) |
| GND | G / GND |
| SCK | GPIO4 |
| MISO | GPIO5 |
| MOSI | GPIO6 |
| CS | GPIO7 |

Il **5 V** indicato è l'alimentazione del breakout con regolatore; non significa applicare 5 V ai GPIO dell'ESP32. Le linee MISO/TXD in ingresso ESP32 devono restare a 3.3 V massimo. Assicurarsi che il 5 V sia disponibile anche nel modo di alimentazione che si userà a impianto finito. Evitare alimentatori rumorosi, fili lunghi, connessioni intermittenti e inserimento/rimozione della scheda durante la scrittura. Formattare microSD FAT32.

## Convertitore RS485 direzione automatica

| Convertitore | ESP32-C3 |
|---|---|
| TXD (uscita TTL del convertitore) | GPIO0 (RX ESP32) |
| RXD (ingresso TTL del convertitore) | GPIO1 (TX ESP32) |
| GND | G / GND |
| VCC | Solo la tensione prevista dal modello in uso |
| A / D+ | Bus 485 A / +, confermare sul manuale inverter |
| B / D- | Bus 485 B / -, confermare sul manuale inverter |

**GPIO10** viene pilotato a vuoto dal codice Aurora come pin DE virtuale: non collegarlo al transceiver automatico. GPIO2, GPIO8 e GPIO9 restano liberi perché sono pin di boot/strapping; GPIO18/19 restano liberi per la USB nativa.

## Sequenza consigliata
1. Scollegare l'alimentazione, effettuare i nuovi collegamenti, verificare con multimetro VCC e GND.
2. Caricare il nuovo firmware (i GPIO sono diversi dalla v1.1.1); non cancellare la flash e non caricare filesystem image.
3. Avviare con sola microSD e verificare `Impostazioni > Archivio microSD` e `[BMG SD]` nel monitor seriale (115200).
4. Aggiungere il modulo RS485, verificare tensione e polarità, poi provare un solo inverter prima di collegare la dorsale.
5. Testare la dashboard da Wi-Fi locale; solo in seguito abilitare WireGuard e verificare handshake e routing sul Raspberry Pi con `sudo wg show`.

## Avvertenze
- Il modulo RS485 economico con TVS/ESD non equivale a un convertitore galvanicamente isolato; per quadri FV professionali è preferibile un convertitore isolato e protetto.
- **La v1.1.2 non è stata compilata né collaudata su hardware fisico** nell'ambiente di preparazione. Eseguire `Build` su PlatformIO e verificare errori prima di caricare.
- Conservare backup della configurazione e microSD prima dell'aggiornamento. I file storici non sono cancellati dal caricamento normale.
