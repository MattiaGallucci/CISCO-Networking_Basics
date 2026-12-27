---
tags: [theory, networking, servizi-applicativi]
aliases: [VoIP, Voice over IP, PSTN, Messaggistica istantanea]
standards: [VoIP]
layers_ports: [L7]
date: 2026-12-27
---

# 📡 Messaggistica di Testo e VoIP

## 📖 Definizione e Ruolo

- **Messaggistica di testo (istantanea / chat)**: consente comunicazioni in tempo reale via Internet (es. Microsoft Teams, WhatsApp, piattaforme social o stand-alone), spesso con supporto simultaneo a documenti, audio e video.
- **VoIP (*Voice over IP*)**: tecnologia che converte i segnali vocali analogici in dati digitali e li incapsula in **pacchetti IP** per trasportare telefonate su Internet.

## ⚙️ Meccanismo e Flusso

- **VoIP su Internet**: utilizza tipicamente una tecnologia *peer-to-peer* simile alla messaggistica istantanea. L'utente configura un nome o ID univoco e necessita di microfono e altoparlanti (o cuffie).
- **Chiamate verso telefoni tradizionali**: le chiamate tra utenti dello stesso servizio Internet sono gratuite; per raggiungere linee fisse o cellulari occorre un **gateway** che si interfacci con la rete telefonica pubblica commutata (**PSTN**).

## 📊 Parametri, Formati e Varianti

| Servizio | Porte / Protocolli | Note |
| :--- | :--- | :--- |
| **Messaggistica istantanea** | Variabili per applicazione | Client web (legati alla piattaforma) o stand-alone cross-device. |
| **VoIP** | Variabili per architettura software | Spesso basato su UDP per ridurre la latenza (vedi [[tcp-e-udp]]). |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **N/D nella fonte**.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[tcp-e-udp]] · [[modello-client-server-e-p2p]]
- **Playbook:** N/D
