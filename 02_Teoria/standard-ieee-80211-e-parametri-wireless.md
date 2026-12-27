---
tags: [theory, networking, wireless-soho]
aliases: [IEEE 802.11, SSID, Mixed Mode, Rete Guest, Frequenze 2.4 e 5 GHz]
standards: [IEEE 802.11, IEEE 802.11a, IEEE 802.11b, IEEE 802.11g, IEEE 802.11n, IEEE 802.11ac]
layers_ports: [L1, L2]
date: 2026-12-27
---

# 📡 Standard IEEE 802.11 e Parametri Wireless

## 📖 Definizione e Ruolo

L'organizzazione **IEEE** (*Institute of Electrical and Electronics Engineers*) definisce gli standard tecnici per le **WLAN** attraverso la famiglia **IEEE 802.11**, regolamentando uso dello spettro radio, *data rate* e metodologie di trasmissione. Commercialmente queste tecnologie sono note come **Wi-Fi**, mentre la **Wi-Fi Alliance** certifica l'interoperabilità tra produttori diversi.

## ⚙️ Meccanismo e Flusso

- **Bande di frequenza non licenziate**: le comunicazioni wireless domestiche utilizzano prevalentemente le bande a **2.4 GHz** e **5 GHz**.
  - **Bluetooth** opera nella banda a 2.4 GHz con corto raggio, bassa velocità e comunicazione simultanea *uno-a-molti* (ideale per periferiche e streaming audio).
  - **IEEE 802.11 (Wi-Fi)** utilizza entrambe le bande (2.4 e 5 GHz) trasmettendo a livelli di potenza nettamente superiori, con raggio di copertura più esteso e *throughput* dati ottimizzato.
- **Identificazione e associazione**: l'**SSID** viene incapsulato nell'header di tutti i frame trasmessi per istruire i client (stazioni wireless, **STA**) su quale rete associare.
- **Compatibilità tra standard**: un client con radio **802.11b/g** non può autenticarsi se l'Access Point forza solo **802.11n** o **802.11ac**. Per supportare client obsoleti si abilita il **Mixed Mode**, che include standard multipli (a/b/g/n/ac) riducendo però le prestazioni complessive della rete.

## 📊 Parametri, Formati e Varianti

| Parametro | Funzione / Formato | Trade-off e Note |
| :--- | :--- | :--- |
| **Network Mode** | Seleziona gli standard supportati (es. `802.11b`, `802.11g`, `802.11n`, `Mixed Mode`). | Standard singolo = massimo throughput ma esclude client non supportati; Mixed Mode = supporta legacy ma degrada le prestazioni globali. |
| **SSID** (*Service Set Identifier*) | Nome univoco della WLAN; stringa alfanumerica *case-sensitive* di max **32 caratteri**. | Presente nell'header dei frame per l'associazione delle STA. |
| **Standard Channel** | Specifica la frequenza operativa. | L'opzione `Auto` permette all'AP di scansionare l'etere e scegliere il canale con minore interferenza logica. |
| **SSID Broadcast** | Abilitato di default; trasmette pubblicamente l'SSID per il *discovery*. | Disabilitarlo obbliga all'inserimento manuale ma **non** è una misura di anti-intrusione valida. |
| **Rete Guest** | SSID dedicato per ospiti o dispositivi non attendibili. | Fornisce accesso aperto o segmentato solo a Internet, inibendo il routing verso la LAN domestica principale. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Non rivelare marca o modello nell'SSID**: includere informazioni sul produttore o sul modello del router nel nome di rete facilita la ricerca di vulnerabilità note o credenziali di default.
- **SSID nascosto ≠ sicurezza**: disabilitare l'SSID Broadcast non impedisce accessi non autorizzati; occorre implementare protocolli di crittografia robusti (es. **WPA2** o superiori, vedi [[wifi-configurazione-e-sicurezza-mobile]]).
- **Segmentazione ospiti**: usare una rete **Guest** per isolare dispositivi non attendibili dalla LAN principale.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[wifi-configurazione-e-sicurezza-mobile]] · [[tecnologie-wireless-mobili]] · [[bluetooth-e-pairing]] · [[porte-router-domestico]]
- **Playbook:** [[configurazione-iniziale-rete-domestica]]
