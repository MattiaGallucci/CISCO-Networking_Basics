---
tags: [theory, networking, fondamenti-media]
aliases: [Banda larga, Cavo, DSL, Rete cellulare, Satellitare, Dial-up]
standards: []
layers_ports: [L1]
date: 2026-12-27
---

# 📡 Tecnologie di Accesso a Internet

## 📖 Definizione e Ruolo

Le tecnologie di accesso di livello fisico connettono utenti domestici, ambienti SOHO e utenti mobili/remoti al proprio **ISP** (vedi [[isp-backbone-e-topologie-accesso]]). Le soluzioni cablate a banda larga (Cavo e DSL) forniscono connettività *always-on* ad alta capacità, mentre cellulare, satellitare e dial-up coprono mobilità, aree remote o scenari legacy.

## ⚙️ Meccanismo e Flusso

- **Cavo**: trasmette i dati sullo stesso cavo coassiale della TV via cavo; un **modem via cavo** separa il traffico dati dalle frequenze TV ed espone un'interfaccia **Ethernet** verso la LAN o l'host.
- **DSL (Digital Subscriber Line)**: sfrutta il doppino telefonico tramite un **modem DSL** che separa il traffico in tre canali dedicati:
  1. **Voce** (permette chiamate senza disconnettere Internet)
  2. **Download** (velocità maggiore)
  3. **Upload** (velocità minore)
- **Rete Cellulare**: utilizza l'infrastruttura radio mobile attraverso stazioni base **BTS (Base Transceiver Station)**.
- **Satellitare**: collega una parabola con linea di vista diretta al satellite.
- **Dial-up (Analogica)**: impegna interamente la linea telefonica analogica tramite modem verso il numero di accesso dell'ISP.

## 📊 Parametri, Formati e Varianti

| Tecnologia | Mezzo / Requisito | Vantaggi | Limiti / Trade-off |
| :--- | :--- | :--- | :--- |
| **Cavo** | Cavo coassiale TV + modem via cavo | Always-on, alta larghezza di banda, uscita Ethernet. | N/D nella fonte. |
| **DSL** | Doppino telefonico + modem DSL | Always-on, voce e dati simultanei su 3 canali. | Qualità e velocità limitate dallo stato del rame e dalla distanza dalla centrale telefonica; upload più lento del download. |
| **Rete Cellulare** | Infrastruttura radio mobile (BTS) | Ideale per la mobilità. | Prestazioni dipendenti da saturazione BTS e hardware dispositivo; banda spesso limitata o tariffata a consumo. |
| **Satellitare** | Parabola con linea di vista diretta | Copertura in assenza di DSL o cavo. | Sensibile a ostacoli (alberi) e meteo; alti costi iniziali hardware; latenze tipicamente elevate. |
| **Dial-up** | Linea telefonica analogica + modem | Soluzione di fallback estrema in mobilità. | Impegna interamente la linea voce; larghezza di banda estremamente ridotta (legacy). |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Limiti fisici e ambientali**: valutare distanza dalla centrale (DSL), saturazione cella BTS (cellulare) e ostacoli/meteo (satellitare) in base allo scenario d'uso.
- **Note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[isp-backbone-e-topologie-accesso]] · [[metodi-trasmissione-dati]] · [[bandwidth-throughput-latenza]]
- **Playbook:** N/D
