---
tags: [theory, networking, servizi-applicativi]
aliases: [SMTP, POP3, IMAP4, Protocolli email, Posta elettronica]
standards: [SMTP, POP3, IMAP4]
layers_ports: [L7, TCP/25, TCP/110, TCP/143]
date: 2026-12-27
---

# 📡 Protocolli di Posta Elettronica: SMTP, POP3 e IMAP4

## 📖 Definizione e Ruolo

La posta elettronica segue un modello client/server in cui ogni server gestisce caselle (*mailbox*) identificate dal formato `utente@azienda.dominio`. I client (desktop come Microsoft Outlook o webmail) si affidano a tre protocolli principali per inviare e ricevere messaggi.

## ⚙️ Meccanismo e Flusso

- **SMTP (*Simple Mail Transfer Protocol*)**: invia i messaggi in uscita dal client al server locale e gestisce il trasferimento da server a server verso provider remoti.
- **POP3 (*Post Office Protocol v3*)**: scarica interamente i messaggi sul dispositivo locale del client. Per impostazione predefinita, **elimina i messaggi dal server** dopo lo scaricamento.
- **IMAP4 (*Internet Message Access Protocol v4*)**: **mantiene nativamente i messaggi sul server**, sincronizzandoli su più dispositivi del client fino all'eliminazione esplicita da parte dell'utente.

## 📊 Parametri, Formati e Varianti

| Protocollo | Porta | Direzione / Funzione | Gestione Messaggi sul Server |
| :--- | :--- | :--- | :--- |
| **SMTP** | `TCP/25` | Invio (client→server, server→server) | Inoltro verso destinazione |
| **POP3** | `TCP/110` | Ricezione (client←server) | Eliminati dal server dopo il download (default) |
| **IMAP4** | `TCP/143` | Ricezione (client←server) | Mantenuti e sincronizzati su più dispositivi |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **N/D nella fonte**.

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[porte-e-socket]] · [[tcp-e-udp]]
- **Playbook:** N/D
