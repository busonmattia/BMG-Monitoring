# BMG Monitoring v0.3 — Catalogo e fonti registri

Questo documento descrive **i profili realmente inclusi nel firmware**, non tutti i registri esistenti in tutte le marche. Il driver esegue soltanto letture Modbus FC03/FC04 e HTTP RPC. Ogni modello/firmware va verificato prima di usare i dati per allarmi O&M.

## Huawei SUN2000 — profilo generico di prima prova

- Potenza AC: 32080, I32, /1000 kW
- Energia totale: 32106, U32, /100 kWh
- Potenza DC: 32064, I32, /1000 kW
- Temperatura: 32087, I16, /10 °C
- Stato: 32089, U16
- Codice guasto: 32090, U16
- Frequenza: 32085, U16, /100 Hz
- Tensioni L1-L2, L2-L3, L3-L1: 32066, 32067, 32068, U16, /10 V (controllare applicabilità)
- PV1 tensione/corrente: 32016/32017, I16, /10 V e /100 A
- PV2 tensione/corrente: 32018/32019, I16, /10 V e /100 A

Fonte Huawei Solar Inverter Modbus Interface Definitions, Issue 09 2025-06-13: https://www.photovoltaikforum.com/core/file-download/512483/ ; per il singolo modello fa fede il manuale ufficiale della versione installata.

## SMA — Sunny Boy / Sunny Tripower Modbus

- Potenza AC 30775, S32 W; energia totale 30529, U32 Wh
- Stato 30201, U32; frequenza 30803, U32 /100 Hz
- Tensioni L1,L2,L3 30783,30785,30787 U32 /100 V
- Correnti L1,L2,L3 30797,30799,30801 U32 /1000 A
- Lato DC 30769,30771,30773: corrente, tensione, potenza (controllare modello)

Fonte SMA: https://files.sma.de/downloads/WEBBOX-MODBUS-TB-US-en-19.pdf e dati di interfaccia SMA Modbus per la serie specifica.

## SolarEdge SunSpec — profilo parziale

- Potenza 40083 (I16), fattore SF in 40084
- Energia 40093 (U32), fattore SF in 40095 (Wh convertiti in kWh)
- Corrente AC 40071 / SF 40075, tensione AC 40079 / SF 40082
- Frequenza AC 40085 / SF 40086
- Potenza DC 40100 / SF 40101; corrente DC 40096 / SF 40097; tensione DC 40098 / SF 40099
- Temperatura 40103 / SF 40106; stato 40107

**Attenzione agli indirizzi**: il profilo usa indirizzi 0-based del blocco SunSpec a offset noto; gli indirizzi PLC 1-based possono essere diversi. SunSpec può avere blocchi a offset dinamico. È necessario verificare il modello reale.
Fonte: https://knowledge-center.solaredge.com/sites/kc/files/sunspec-implementation-technical-note.pdf

## Sensori irraggiamento meteocontrol/IMT

- `Si-RS485TC-T-MB`: irraggiamento registro 0, U16, FC04, fattore 0,1 W/m²; temperatura registro 7, I16, FC04, fattore 0,1 °C
- `Si-RS485TC-2T-MB`: gli stessi più temperatura esterna registro 8, I16, FC04, fattore 0,1 °C

Fonte tecnica IMT: https://imt-technology.com/fileadmin/docs/en/products/SMA-settings_IM_EN.pdf (pagina 4).
Fonte collegamenti meteocontrol: https://help-center.meteocontrol.com/en/blue-log-xm-xc/latest/si-rs485tc-t-mb-si-rs485tc-2t-mb-si-rs485tc-t-tm-mb-modbus-rtu

## Shelly

- Shelly Pro 3EM / alcuni 3EM recenti: `GET /rpc/EM.GetStatus?id=0` per `total_act_power` (W) e `GET /rpc/EMData.GetStatus?id=0` per contatori `a_total_act_energy`, `b_total_act_energy`, `c_total_act_energy` (Wh).
- Shelly EM Gen3 / Pro EM a canale: `GET /rpc/EM1.GetStatus?id=N` per `act_power` (W), `GET /rpc/EM1Data.GetStatus?id=N` per `total_act_energy` (Wh).
- Richiesto HTTP RPC locale abilitato, senza autenticazione aggiuntiva. Questi prodotti **non condividono tutti la stessa API**; lo Shelly EM classico Gen1 non è incluso.

Fonti: https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/EM/ e https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/EM1/

## Altre marche

Fronius, Sungrow, GoodWe, Solis, Growatt, Kostal, Delta e altri: il wizard include le marche e la configurazione libera Modbus. **Non esiste un unico profilo garantito** per tutti i modelli. Per implementare un preset specifico è necessario il manuale dei registri di quella serie; nessun registro non verificato viene inserito automaticamente.

## Limiti del prototipo

La v0.3 non è un sostituto certificato di datalogger industriali: nessuna verifica automatica identità del dispositivo, nessuna interpretazione completa dei codici guasto proprietari, nessuna memorizzazione dello storico di tutti i parametri extra, nessun controllo inverter. Lo storico attuale conserva la potenza totale e la potenza per dispositivo. I dettagli aggiuntivi sono letture correnti con timestamp relativo e sono visibili espandendo il dispositivo nella dashboard.
