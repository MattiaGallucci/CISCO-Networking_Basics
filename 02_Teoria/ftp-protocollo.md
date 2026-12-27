---
tags: [theory, networking, servizi-applicativi]
aliases: [FTP, File Transfer Protocol, FileZilla]
standards: [FTP]
layers_ports: [L7, TCP/20, TCP/21]
date: 2026-12-27
---

# 📡 File Transfer Protocol (FTP)

## 📖 Definizione e Ruolo

Il **FTP (*File Transfer Protocol*)** fornisce un metodo standardizzato e affidabile per il trasferimento interattivo di file (upload e download) e la gestione remota (eliminare, spostare, rinominare documenti) tra sistemi client e server.

## ⚙️ Meccanismo e Flusso

Per gestire separatamente comandi di controllo e flussi di dati, FTP utilizza **simultaneamente due porte TCP**:

1. **Porta TCP 21 (Controllo)**: avvia la sessione, gestisce l'autenticazione e trasporta i comandi.
2. **Porta TCP 20 (Dati)**: trasferisce esclusivamente i file da e verso il server una volta aperta la sessione di controllo.

I client FTP dedicati con GUI (es. **FileZilla**) mostrano tipicamente due pannelli (file locali e file remoti) e richiedono:
- **Host**: indirizzo del server FTP (es. `ftp.example.com`).
- **Username e Password**: credenziali di accesso (sui server pubblici si usa tipicamente l'utente `anonymous`).

## 📊 Parametri, Formati e Varianti

| Canale FTP | Porta | Funzione |
| :--- | :--- | :--- |
| **Controllo** | `TCP/21` | Apertura sessione, autenticazione, comandi di gestione |
| **Dati** | `TCP/20` | Trasferimento effettivo dei file (upload/download) |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **N/D nella fonte**.

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[porte-e-socket]] · [[tcp-e-udp]]
- **Playbook:** N/D
