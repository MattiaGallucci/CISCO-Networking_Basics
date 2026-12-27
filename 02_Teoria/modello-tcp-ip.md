---
tags: [theory, networking, fondamenti-media]
aliases: [TCP/IP, Modello TCP/IP, Modello Internet]
standards: [TCP/IP]
layers_ports: [L1, L2, L3, L4, L5, L6, L7]
date: 2026-12-27
---

# 📡 Il Modello TCP/IP

## 📖 Definizione e Ruolo

Il modello **TCP/IP** (originariamente noto come *modello Internet*) è un **modello di protocollo** creato negli anni '70 che struttura le funzioni di comunicazione di rete in **4 livelli sovrapposti**. È lo standard *de facto* di Internet.

Un modello a livelli (*layered model*) facilita la progettazione con interfacce chiare, promuove l'interoperabilità multivendor, isola le modifiche tecnologiche a un singolo livello e fornisce un vocabolario comune.

## ⚙️ Meccanismo e Flusso

I quattro livelli collaborano verticalmente lungo lo stack di comunicazione:

1. **Applicazione (*Application*)**: rappresenta i dati per l'utente, occupandosi di codifica e controllo del dialogo.
2. **Trasporto (*Transport*)**: supporta la comunicazione end-to-end tra dispositivi su reti eterogenee.
3. **Internet**: determina il percorso logico migliore per l'instradamento dei dati attraverso l'infrastruttura.
4. **Accesso di Rete (*Network Access*)**: controlla i dispositivi hardware e le tecnologie per l'accesso ai mezzi trasmissivi.

## 📊 Parametri, Formati e Varianti

| Livello TCP/IP | Funzione Principale | Equivalenza OSI |
| :--- | :--- | :--- |
| **4. Applicazione** | Dati utente, codifica e controllo del dialogo | Livelli 5, 6 e 7 (Sessione, Presentazione, Applicazione) |
| **3. Trasporto** | Comunicazione end-to-end tra dispositivi | Livello 4 (Trasporto) |
| **2. Internet** | Indirizzamento e percorso logico migliore | Livello 3 (Rete) |
| **1. Accesso di Rete** | Controllo hardware e accesso ai mezzi trasmissivi | Livelli 1 e 2 (Fisico e Data Link) |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Limite di astrazione ai livelli inferiori**: il TCP/IP descrive solo i protocolli della propria suite e non specifica i dettagli fisici o di segnalazione elettrica sul mezzo trasmissivo; per questi aspetti e per il troubleshooting dei livelli bassi si affianca il modello [[modello-osi]].

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[modello-osi]] · [[protocolli-e-standard-di-rete]]
- **Playbook:** N/D
