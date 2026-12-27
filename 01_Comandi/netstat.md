---
tags: [command, networking, trasporto-porte]
aliases: [netstat -n]
os_platform: "Windows"
layer_osi: "L4"
date: 2026-12-27
---

# 🖥️ netstat

## 📖 Descrizione e Funzionamento

Utility da terminale utilizzata per monitorare il traffico e le connessioni attive al **Livello di Trasporto (L4)**. Elenca i protocolli in uso, l'indirizzo locale con relativa porta, l'indirizzo remoto (*foreign address*) e lo stato della connessione TCP (es. `ESTABLISHED`, `LISTENING`).

## 💻 Sintassi Base

```text
netstat [-n]
```

## 🚩 Opzioni e Parametri Principali

- `-n` → **Formato numerico:** Forza la visualizzazione di tutti gli indirizzi IP e dei numeri di porta in formato numerico, evitando la risoluzione DNS dei nomi di dominio e dei nomi applicativi (es. mostra `80` invece di `http`) e velocizzando l'output.

## 🚀 Utilizzi Pratici e Lettura Output

### 1. Monitoraggio delle connessioni attive

- **Obiettivo:** Individuare connessioni TCP attive o inattese verso host esterni.
- **Comando:**
  ```text
  netstat
  ```
- **Output / Lettura:**
  ```text
  Active Connections

    Proto Local Address           Foreign Address             State
    TCP   192.168.1.124:3126      192.168.0.2:netbios-ssn     ESTABLISHED
    TCP   192.168.1.124:3158      207.138.126.152:http        ESTABLISHED
    TCP   192.168.1.124:3159      207.138.126.169:http        ESTABLISHED
    TCP   192.168.1.124:3161      sc.msn.com:http             ESTABLISHED
    TCP   192.168.1.124:3166      www.example.com:http        ESTABLISHED
  ```
  - `Proto`: protocollo di trasporto (`TCP`).
  - `Local Address`: socket locale (`IP:porta`).
  - `Foreign Address`: socket remoto (IP/nome host e porta/servizio).
  - `State`: stato della sessione TCP (es. `ESTABLISHED`, `LISTENING`).

## ⚠️ Limiti, Note OS e Sicurezza

- **Requisiti / Differenze OS:** L'output di esempio è relativo a Windows.
- **Falsi Positivi / Negativi:** Per impostazione predefinita tenta di risolvere IP e porte in nomi; usare `-n` per evitare ritardi DNS.
- **Sicurezza:** Connessioni TCP inattese o inspiegabili possono segnalare l'intrusione di utenti non autorizzati o la presenza di malware che comunica verso l'esterno.

## 🔗 Argomenti Correlati

- **Teoria:** [[tcp-e-udp]] · [[porte-e-socket]]
- **Playbook:** N/D
