---
tags: [theory, networking, fondamenti-media]
aliases: [Ethernet, Cat 5e, Cavo coassiale, Fibra ottica, RJ-45]
standards: [Ethernet]
layers_ports: [L1]
date: 2026-12-27
---

# 📡 Cavi e Mezzi Trasmissivi LAN

## 📖 Definizione e Ruolo

Nonostante la diffusione delle reti wireless, molti scenari richiedono collegamenti fisici dedicati tramite **switch** per evitare la saturazione della banda condivisa. Il protocollo dominante per le connessioni cablate locali è **Ethernet**, che supporta diversi mezzi trasmissivi.

## ⚙️ Meccanismo e Flusso

- **Collegamento degli host**: gli host si connettono tipicamente tramite cavi patch **Ethernet**, spesso non schermati e terminati con connettori **RJ-45**.
- **Riduzione delle interferenze (twisted pair)**: nei cavi in rame a coppie intrecciate, l'intreccio dei fili riduce significativamente le interferenze elettromagnetiche (**EMI**) e la diafonia.
- **Propagazione ottica**: nei cavi in fibra ottica i dati digitali vengono trasmessi sotto forma di impulsi luminosi.

## 📊 Parametri, Formati e Varianti

| Tipo di Cavo | Struttura Fisica | Caratteristiche Principali |
| :--- | :--- | :--- |
| **Categoria 5e (Cat 5e)** | 4 coppie di fili in rame intrecciati (*twisted pair*) | Cablaggio LAN in rame più diffuso; riduce EMI e diafonia. |
| **Cavo Coassiale** | Conduttore interno, strato isolante tubolare, schermatura conduttiva, guaina esterna | Impiegato anche per collegamenti via cavo verso il modem/ISP. |
| **Cavo in Fibra Ottica** | Filamenti di vetro o plastica sottili | Trasmette impulsi luminosi (fotoni anziché elettroni); fisicamente immune alle **EMI**; larghezza di banda elevatissima su lunghissime distanze. Standard di riferimento per backbone, provider telefonici, data center e ambienti enterprise. |

### Dettagli aggiuntivi di struttura e impiego

- **Doppino intrecciato (codice colore)**: per garantire la corretta terminazione hardware, all'interno di ogni coppia un filo è a **tinta unita** e il compagno presenta la **stessa tinta a strisce su sfondo bianco**.
- **Cavo Coassiale**: ampiamente impiegato per reti TV via cavo e sistemi di comunicazione satellitare; ha nucleo centrale rigido in rame e schermatura metallica intrecciata, progettato come linea di trasmissione per segnali ad alta frequenza e banda larga.

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Scelta cablato vs wireless**: preferire connessioni cablate dedicate tramite switch nei casi in cui si voglia evitare la saturazione della banda wireless condivisa.
- **Altre note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[metodi-trasmissione-dati]] · [[bandwidth-throughput-latenza]] · [[porte-router-domestico]]
- **Playbook:** [[configurazione-iniziale-rete-domestica]]
