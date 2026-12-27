---
tags: [theory, networking, fondamenti-media]
aliases: [Client-Server, Peer-to-Peer, P2P, Ruoli Host]
standards: []
layers_ports: []
date: 2026-12-27
---

# 📡 Modello Client-Server e Reti Peer-to-Peer (P2P)

## 📖 Definizione e Ruolo

I computer connessi a una rete che partecipano attivamente alla comunicazione sono definiti **host**. In base al software installato, un host assume il ruolo di:

- **Server**: fornisce servizi (es. pagine web, email, archiviazione file) ad altri dispositivi.
- **Client**: richiede e visualizza le informazioni fornite dai server (es. tramite browser web).
- **Entrambi**: un singolo computer può eseguire simultaneamente più software server (es. web, email e file server) e molteplici applicativi client, permettendo connessioni indipendenti verso più servizi contemporaneamente.

## ⚙️ Meccanismo e Flusso

- **Architettura Client-Server**: i client si interfacciano centralmente a server dedicati per richiedere e ricevere servizi.
- **Reti Peer-to-Peer (P2P)**: comuni in ambienti domestici e piccoli uffici, i computer operano simultaneamente sia da client che da server. La topologia minima collega due PC direttamente; per reti più ampie si utilizza un apparato come uno **switch**.
- **Applicazioni P2P e modello ibrido**: consentono a un dispositivo di agire dinamicamente come client e server nella stessa comunicazione. Nel modello **ibrido**, i file risiedono in modo decentralizzato sui singoli **peer**, mentre il sistema interroga un server di indicizzazione centralizzato (directory) solo per localizzare le risorse.

## 📊 Parametri, Formati e Varianti

| Aspetto | Vantaggi delle reti P2P | Svantaggi delle reti P2P |
| :--- | :--- | :--- |
| **Gestione e costi** | Configurazione semplice e abbattimento dei costi (nessun server dedicato o apparato complesso). | Mancanza di amministrazione centralizzata. |
| **Uso tipico** | Efficaci per trasferimento file e condivisione stampanti. | Assenza di scalabilità. |
| **Sicurezza e prestazioni** | N/D | Sicurezza inferiore; possibile degrado delle prestazioni dell'host saturato dal doppio ruolo richiesta/risposta. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Rischi P2P**: la mancanza di amministrazione centralizzata espone le reti P2P a un livello di sicurezza inferiore rispetto ai modelli centralizzati con server dedicati.
- **Limiti prestazionali**: la scalabilità è assente e il doppio ruolo client/server può saturare le risorse del singolo host.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[infrastruttura-e-dispositivi-rete]] · [[internet-e-classificazione-reti]]
- **Playbook:** N/D
