---
tags: [theory, networking, sicurezza-rete]
aliases: [Telnet, SSH, Secure Shell, vty, Terminale virtuale]
standards: [Telnet, SSH]
layers_ports: [L7, TCP/22, TCP/23]
date: 2026-12-27
---

# 📡 Accesso Remoto: Telnet vs SSH

## 📖 Definizione e Ruolo

Tramite software di emulazione terminale (es. **Tera Term**, **PuTTY**), gli amministratori si collegano da remoto alla CLI di server, router o switch specificando nome host o indirizzo IP e credenziali. I due protocolli principali sono:

- **Telnet (`TCP/23`)**: protocollo storico basato su testo che crea una sessione di **terminale virtuale (`vty`)**.
- **SSH (*Secure Shell*, `TCP/22`)**: alternativa sicura sviluppata per sostituire Telnet.

## ⚙️ Meccanismo e Flusso

- **Telnet**: sviluppato nei primi anni '70, emula un terminale testuale via software creando una sessione `vty` senza bisogno di cavo fisico. Consente controllo completo (avvio/arresto processi, riconfigurazione, arresto sistema).
- **SSH**: fornisce autenticazione più robusta e **crittografa l'intero trasporto dei dati della sessione**.

## 📊 Parametri, Formati e Varianti

| Protocollo | Porta | Crittografia | Autenticazione | Stato consigliato |
| :--- | :--- | :--- | :--- | :--- |
| **Telnet** | `TCP/23` | **Nessuna (plaintext)** | Login/password in chiaro | Da evitare in produzione |
| **SSH** | `TCP/22` | **Integrale** | Più robusta | Best practice assoluta |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Vulnerabilità critica di Telnet**: tutti i dati, incluse credenziali di accesso, viaggiano in **testo in chiaro (*plaintext*)**; qualsiasi *sniffer* sulla stessa rete può intercettarli e leggerli facilmente.
- **Best practice**: utilizzare **sempre SSH al posto di Telnet** in qualsiasi ambiente di produzione.

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[porte-e-socket]] · [[tcp-e-udp]]
- **Playbook:** N/D
