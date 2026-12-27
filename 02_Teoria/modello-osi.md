---
tags: [theory, networking, fondamenti-media]
aliases: [OSI, Modello OSI, ISO/OSI, Confronto OSI e TCP/IP]
standards: [ISO/OSI]
layers_ports: [L1, L2, L3, L4, L5, L6, L7]
date: 2026-12-27
---

# 📡 Il Modello di Riferimento OSI e Confronto con TCP/IP

## 📖 Definizione e Ruolo

Le architetture di rete si descrivono tramite due categorie di modelli:

- **Modello di Protocollo**: descrive fedelmente la struttura e le funzioni di una suite specifica (es. [[modello-tcp-ip]]).
- **Modello di Riferimento**: descrive le funzioni necessarie a ciascun livello senza vincolarne l'implementazione tecnologica, facilitando progettazione e troubleshooting.

Il modello di riferimento più diffuso è l'**OSI (*Open Systems Interconnection*)**, sviluppato dall'**ISO** (*International Organization for Standardization*), articolato in **7 livelli**.

## ⚙️ Meccanismo e Flusso

| Livello OSI | Nome | Funzione |
| :--- | :--- | :--- |
| **7** | **Applicazione (*Application*)** | Protocolli per la comunicazione diretta processo-processo. |
| **6** | **Presentazione (*Presentation*)** | Rappresentazione e formattazione comune dei dati trasferiti. |
| **5** | **Sessione (*Session*)** | Organizzazione e sincronizzazione del dialogo e dello scambio dati tra applicazioni. |
| **4** | **Trasporto (*Transport*)** | Segmentazione, trasferimento e riassemblaggio per la comunicazione affidabile tra host. |
| **3** | **Rete (*Network*)** | Indirizzamento e scambio di pacchetti tra nodi identificati. |
| **2** | **Data Link** | Scambio di frame fisici tra dispositivi su un mezzo condiviso. |
| **1** | **Fisico (*Physical*)** | Specifiche meccaniche, elettriche e procedurali per trasmettere i singoli bit sul canale. |

## 📊 Parametri, Formati e Varianti

**Confronto diretto OSI vs TCP/IP:**

- **OSI L3 (Rete)** ↔ **TCP/IP Internet**: indirizzamento e instradamento logico.
- **OSI L4 (Trasporto)** ↔ **TCP/IP Trasporto**: segmentazione e affidabilità end-to-end.
- **OSI L5–L7 (Sessione, Presentazione, Applicazione)** ↔ **TCP/IP Applicazione**: racchiuse funzionalmente in un unico livello superiore.
- **OSI L1–L2 (Fisico, Data Link)** ↔ **TCP/IP Accesso di Rete**: l'OSI separa logicamente l'accesso al mezzo dalle specifiche elettriche.

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Vantaggio diagnostico**: poiché separa chiaramente il livello Fisico (L1) dal Data Link (L2), il modello OSI è preferito dai tecnici per descrivere e diagnosticare problemi ai livelli inferiori dell'infrastruttura.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[modello-tcp-ip]] · [[protocolli-e-standard-di-rete]]
- **Playbook:** N/D
