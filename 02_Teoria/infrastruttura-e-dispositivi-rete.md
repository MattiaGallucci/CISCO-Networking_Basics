---
tags: [theory, networking, fondamenti-media]
aliases: [Dispositivi finali, End Device, Host, Dispositivi intermedi, Infrastruttura di rete]
standards: []
layers_ports: [L1, L2, L3]
date: 2026-12-27
---

# 📡 Infrastruttura e Dispositivi di Rete

## 📖 Definizione e Ruolo

Il percorso di un messaggio tra sorgente e destinazione si appoggia su un'infrastruttura logica e fisica che fornisce un canale di comunicazione stabile. L'hardware di rete è classificabile in tre macro-categorie: **dispositivi finali**, **dispositivi intermedi** e **mezzi di trasmissione**.

## ⚙️ Meccanismo e Flusso

- **Dispositivi finali (End Device / Host)**: costituiscono l'interfaccia diretta tra utente e rete; fungono esclusivamente da sorgente o destinazione dei messaggi.
- **Identificazione e indirizzamento**: per individuare univocamente i nodi nella topologia si usano gli **indirizzi di rete**. Quando un host mittente avvia una sessione, utilizza l'indirizzo dell'host di destinazione affinché il messaggio venga correttamente instradato.
- **Interconnessione**: i dispositivi intermedi (es. **switch**, **router**, **access point**) e i mezzi trasmissivi (cablati o wireless) trasportano i messaggi tra sorgente e destinazione (vedi [[metodi-trasmissione-dati]]).

## 📊 Parametri, Formati e Varianti

| Macro-categoria | Esempi Documentati | Ruolo |
| :--- | :--- | :--- |
| **Dispositivi finali (Host)** | Workstation, laptop, file server, web server, stampanti di rete, apparati di teleconferenza, telecamere di sicurezza, smartphone, tablet, lettori di codici a barre | Sorgente o destinazione finale dei messaggi e interfaccia utente. |
| **Dispositivi intermedi** | Switch, router, access point (AP) | Interconnessione e instradamento dei flussi tra gli host. |
| **Mezzi di trasmissione** | Cablaggi fisici (visibili), frequenze radio e onde infrarosse (invisibili / wireless) | Supporto fisico del segnale tra i dispositivi. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **N/D nella fonte**.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[modello-client-server-e-p2p]] · [[metodi-trasmissione-dati]] · [[ecosistema-dispositivi-iot]] · [[isp-backbone-e-topologie-accesso]]
- **Playbook:** N/D
