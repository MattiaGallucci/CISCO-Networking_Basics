---
tags: [theory, networking, fondamenti-media]
aliases: [ISP, Internet Backbone, Dorsale Internet, Router integrato]
standards: []
layers_ports: [L1, L3]
date: 2026-12-27
---

# 📡 ISP, Backbone Internet e Topologie di Accesso

## 📖 Definizione e Ruolo

Un **ISP (Internet Service Provider)** collega la rete locale dell'utente a **Internet**. Può essere un operatore via cavo, telefonico, cellulare o un provider indipendente che affitta larghezza di banda. Molti ISP offrono anche servizi aggiuntivi come hosting web, archiviazione di rete, account email e backup automatizzati.

## ⚙️ Meccanismo e Flusso

- **Architettura gerarchica e Backbone**: l'infrastruttura globale si basa sull'interconnessione gerarchica degli ISP. Il nucleo centrale, chiamato **Internet backbone** (dorsale), è composto da collegamenti ad altissima velocità tra le principali aree metropolitane, realizzati principalmente in **fibra ottica** (sotterranea tra città e tramite cavi sottomarini tra continenti).
- **Accesso utente finale**: mentre il backbone impiega fibra ottica, switch e router di fascia alta, la connessione domestica/SOHO è semplificata e avviene tramite modem o router integrato.

## 📊 Parametri, Formati e Varianti

| Topologia di Connessione all'ISP | Componenti | Caratteristiche e Sicurezza |
| :--- | :--- | :--- |
| **Connessione diretta al modem** | Computer collegato direttamente al modem | Approccio basilare; non filtra il traffico in ingresso ed espone l'host a gravi rischi di sicurezza. |
| **Router integrato (standard)** | Router + switch integrato + AP wireless | Connette la LAN all'ISP, gestisce host cablati e wireless, assegna indirizzamento IP ai client locali e fornisce funzioni di sicurezza per isolare la rete interna. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Evitare il collegamento diretto al modem**: esporre direttamente un host al modem priva il sistema di filtraggio del traffico in ingresso.
- **Buona pratica**: utilizzare un **router integrato** per isolare la rete locale interna dall'esterno e gestire centralmente connettività cablata, wireless e indirizzamento IP.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[internet-e-classificazione-reti]] · [[infrastruttura-e-dispositivi-rete]] · [[tecnologie-accesso-internet]]
- **Playbook:** N/D
