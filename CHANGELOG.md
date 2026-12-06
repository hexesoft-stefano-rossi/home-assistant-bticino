# Changelog

Elenco delle novità, migliorie e correzioni introdotte in ogni versione
dell'add-on Hexesoft Inim Bridge, descritte dal punto di vista di chi lo
usa in Home Assistant.

Il numero di versione segue la convenzione MAJOR.MINOR.PATCH:
- **MAJOR**: cambia qualcosa che richiede un intervento di configurazione
  (per esempio modificare il file delle impostazioni dell'add-on o rifare
  la dashboard).
- **MINOR**: nuove funzioni che si aggiungono senza rompere quelle esistenti.
- **PATCH**: correzioni di bug o migliorie che non cambiano il modo di
  usare l'add-on.

---

## 2.5.13

### Modifiche coordinamento col Mitsubishi Bridge
- **Il canale di health-check del Mitsubishi migra da
  `hexesoft_gateway/status` a `mitsubishi_bridge/status`.** Il Mitsubishi 2.6.1
  ha spostato il Last Will del suo client MQTT sul topic HA locale, cosi' che
  anche in caso di crash brutale il sensore "Status" del bridge Mitsubishi
  diventi `unavailable` in HA (prima restava "Online" al kill). Il BTicino
  segue il nuovo canale per decidere se rispondere ai poll #17 al posto di
  F459 fisico. Match case-insensitive sul payload: la semantica del gateway
  (o F459 o MT, mai insieme) non cambia.
- **Pulizia automatica del retained legacy**: al primo startup la 2.5.13
  pubblica empty retained su `hexesoft_gateway/status`, cosi' MQTT Explorer
  e HA non mostrano piu' il fantasma su quel topic.
- Il canale `hexesoft_gateway/climate/*` (ordini light/fan MT -> BT e poll
  #17 reply) resta invariato: solo lo status di vita del MT cambia topic.

### Modalita' operative (invariate)
- **Collegato a Mitsubishi** — il BT risponde ai poll #17 e inoltra i fan
  wall al VRF quando `mitsubishi_bridge/status` = "Online". Il gateway MT
  guida i condizionatori via ordini `hexesoft_gateway/climate/*`.
- **Stand-alone** (F459 fisico oppure solo SCS BT) — se `mitsubishi_bridge/status`
  = "Offline" o non presente, il BT tace sui poll #17 e F459 fisico (se c'e')
  risponde per conto suo. Luci, tapparelle, termostati, contatori, GPIO,
  pulsanti, relay, binary_sensor del BT funzionano identici.

### Richiede
**Mitsubishi Bridge 2.6.1 o superiore** quando si usa l'integrazione VRF.
Aggiornare i due add-on insieme (nessuna retrocompatibilita' col MT <= 2.6.0).

---

## 2.5.12

### Migliorie (preventive)
- **`object_id` esplicito in ogni discovery** (luci, tapparelle, termostati,
  contatori energia, sensori diagnostici del termostato, pulsanti, relè,
  attuatori, binary_sensor, bridge status/scan). Il valore e' uno slug
  deterministico del nome del dispositivo o della sotto-entity (NFKD +
  `[a-z0-9_]` + collasso degli underscore, stesso identico algoritmo di
  `homeassistant.util.slugify`).

### Perche'
HA usa `object_id` SOLO alla prima creazione di una entity nel registro, per
decidere l'`entity_id` iniziale. Per le entity gia' esistenti il campo viene
ignorato: **nessuna automazione o card Lovelace si rompe aggiornando a
2.5.12**. Il beneficio e' per il futuro — nuova entity scoperta dal bus,
reset del registro HA, cambio nome di un dispositivo in config.yaml — dove
l'`entity_id` generato sara' prevedibile e allineato al nome, invece di
derivare dal `unique_id` tecnico (es. `sensor.bticino_bridge_power_1_1`).
Stesso pattern introdotto in Inim 1.2.15.

---

## 2.5.11

### Migliorie
- **Indirizzo IP del gateway F459 ora diventa un link "Visita dispositivo"
  cliccabile in HA.** Il campo `device.configuration_url` punta a
  `http://<IP del gateway>`, cosi' dalla scheda del bridge in HA un click apre
  l'interfaccia web del gateway nel browser.
- **Modello dinamico nel riquadro info.** Il campo `device.model` del bridge
  padre non e' piu' il fisso `"SCS Gateway"` ma riflette il valore letto dal
  bus (es. `"SCS Gateway Modello 200"`). Aggiornato alla prima risposta WHO=13.

### Rimozioni
- **Sensori diagnostici "Modello", "Indirizzo IP", "Subnet Mask" rimossi.**
  I primi due confluiscono rispettivamente in `device.model` e
  `device.configuration_url` (vedi sopra). "Subnet Mask" era informazione poco
  utile in diagnostica HA: chi serve davvero la subnet puo' leggerla
  dall'interfaccia web F459 (ora raggiungibile con un click).
- **Sensore "Modalità" (BT solo / BT+F459 / BT+MT) rimosso** e con esso il
  loop periodico `PublishModalitaLoopAsync` che lo aggiornava ogni 30 secondi.
  Era informazione tecnica raramente consultata; chi vuole sapere se il sistema
  gira in modalita' condivisa con Mitsubishi puo' guardare lo `status` del
  bridge Mitsubishi direttamente (`mitsubishi_bridge/status`).

Al termine di queste rimozioni **la sezione Diagnostica del bridge in HA e'
completamente vuota**: tutte le info tecniche (firmware, hardware, modello, URL)
sono ora nel riquadro "Informazioni sul dispositivo", coerentemente con Inim
e Fluidra.

### Pulizia automatica dei retained obsoleti
`PublishGatewayAsync` all'avvio pubblica payload vuoto retained su:
- `bticino_bridge/bridge/mac/state`
- `bticino_bridge/bridge/firmware/state`
- `bticino_bridge/bridge/ip/state`
- `bticino_bridge/bridge/model/state`
- `bticino_bridge/bridge/netmask/state`
- `bticino_bridge/modalita/state`

I config topic HA delle entity obsolete vengono rimossi come sempre da
`CleanOrphanedDevicesFromMqttAsync`.

### Attenzione per chi aggiorna
Se hai automazioni, template o card Lovelace che referenziano i vecchi sensori
diagnostici (`sensor.bticino_bridge_hexesoft_gateway_system_*_state` o
`sensor.bticino_bridge_hexesoft_modalita`), dopo l'aggiornamento restituiranno
"unavailable". Vanno sostituite con i rispettivi attributi del device.

---

## 2.5.10

### Migliorie
- **`manufacturer` del bridge padre allineato agli altri bridge Hexesoft.** Era
  solo `"Hexesoft"`, ora e' `"Hexesoft (BTicino)"` (coerente con i device figli
  che gia' usavano la stessa stringa, e con il pattern Inim/Fluidra). In HA la
  scheda del dispositivo "Hexesoft Bticino Bridge" mostra ora `da Hexesoft (BTicino)`
  invece del generico `da Hexesoft`.

### Rimozioni
- **Sensori "Versione Firmware" e "MAC Address" del gateway rimossi dalla
  sezione Diagnostica.** Erano duplicati informativi: la stessa informazione e'
  ora direttamente nel riquadro info del bridge in HA (`sw_version` -> "Firmware",
  `hw_version` -> "Hardware"), coerentemente con Inim e Fluidra. I vecchi state
  topic (`bticino_bridge/bridge/mac/state`, `bticino_bridge/bridge/firmware/state`)
  vengono svuotati sul broker all'avvio, e i config topic HA del discovery
  obsoleto vengono eliminati dal ciclo CleanOrphanedDevicesFromMqttAsync.

  Restano come sensori diagnostici separati: Modello, Indirizzo IP, Subnet Mask
  (non duplicano informazioni del device).

### Attenzione per chi aggiorna
Se hai automazioni, template o card Lovelace che referenziano
`sensor.bticino_bridge_hexesoft_gateway_system_firmware_state` o
`sensor.bticino_bridge_hexesoft_gateway_system_mac_state`, dopo l'aggiornamento
restituiranno "unavailable". Puoi sostituirle con l'attributo `sw_version` /
`hw_version` del device, oppure riferirti ai sensori che restano (Modello, IP,
Subnet Mask) se ti serve monitorare lo stato del gateway.

---

## 2.5.9

### Migliorie
- **Firmware e MAC del gateway F459 ora visibili nella scheda del dispositivo
  "Hexesoft BTicino Bridge" in Home Assistant.** Erano gia' letti dal bus (WHO 13)
  ed esposti come sensori in Diagnostica (`Versione Firmware`, `MAC Address`),
  ma mancavano nei campi `sw_version` e `hw_version` del device MQTT. Risultato:
  il riquadro info del bridge in HA mostrava solo nome e modello, a differenza
  degli altri bridge Hexesoft (Inim mostra firmware+serial PR500, Fluidra mostra
  firmware+SN della heatpump).

  Dalla 2.5.9 il bridge salva in memoria i valori ricevuti dal gateway e li
  inserisce in `device.sw_version` (firmware F459) e `device.hw_version` (MAC).
  Il discovery del bridge viene ripubblicato dopo `RequestAllDataAsync` cosi'
  HA aggiorna la scheda appena i dati arrivano dal bus (tipicamente entro 1-2
  secondi dall'avvio). I sensori diagnostici esistenti restano invariati per
  compatibilita' con dashboard e automazioni che li usano.

### Notes tecniche
- `Gateway.Firmware` e `Gateway.MacAddress` sono proprieta' nullable, popolate
  solo quando l'F459 risponde ai WHAT 16/12. Se l'F459 e' offline all'avvio,
  il device in HA resta senza sw/hw_version finche' il bridge non ri-interroga
  (al prossimo scan manuale o riavvio).

---

