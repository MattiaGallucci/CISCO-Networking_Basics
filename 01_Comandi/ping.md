---
tags: [command, networking, troubleshooting]
aliases: [ping loopback]
os_platform: "Windows"
layer_osi: "L3"
date: 2026-12-27
---

# 🖥️ ping

## 📖 Descrizione e Funzionamento

Utility diagnostica a riga di comando utilizzata per verificare la raggiungibilità e il corretto funzionamento dello stack di rete. Se eseguita verso un indirizzo di **loopback** (`127.0.0.0/8`), instrada il traffico internamente verso l'host locale per verificare il corretto funzionamento dello **stack TCP/IP** locale.

## 💻 Sintassi Base

```text
ping <indirizzo-ip>
```

## 🚩 Opzioni e Parametri Principali

- `<indirizzo-ip>` → **Destinazione:** Indirizzo IP o nome di dominio da testare (es. `127.0.0.1` o `127.1.1.1` per il test dello stack TCP/IP locale; `10.10.10.1` per il gateway).
- `-t` → Ping continuo fino all'arresto (`Ctrl+C`; `Ctrl+Break` per statistiche parziali).
- `-a` → Risolve gli indirizzi in nomi host.
- `-n count` → Numero di richieste echo da inviare (default Windows: `4`).
- `-l size` → Dimensione del buffer di invio.
- `-f` → Imposta il flag *Don't Fragment* (solo IPv4).
- `-i TTL` → Imposta il valore *Time To Live*.
- `-v TOS` → *Type Of Service* (solo IPv4, deprecato).
- `-r count` → Registra la rotta per `count` hop (solo IPv4).
- `-s count` → Timestamp per `count` hop (solo IPv4).
- `-j host-list` / `-k host-list` → *Loose* / *Strict source route* (solo IPv4).
- `-w timeout` → Timeout in millisecondi per ogni risposta.
- `-R` → Usa *routing header* per testare la rotta inversa (solo IPv6; deprecato per **RFC 5095**).
- `-S srcaddr` → Indirizzo sorgente da utilizzare.
- `-c compartment` → Identificatore del compartimento di routing.
- `-p` → Ping verso un indirizzo provider Hyper-V Network Virtualization.
- `-4` / `-6` → Forza l'uso di IPv4 o IPv6.

## 🚀 Utilizzi Pratici e Lettura Output

### 1. Test dello stack TCP/IP locale (Loopback)

- **Obiettivo:** Verificare il corretto funzionamento dello stack TCP/IP locale sull'host senza coinvolgere il mezzo fisico esterno.
- **Comando:**
  ```text
  ping 127.0.0.1
  ```
- **Output / Lettura:**
  ```text
  Pinging 127.0.0.1 with 32 bytes of data:
  Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
  Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
  Reply from 127.0.0.1: bytes=32 time<1ms TTL=128
  Reply from 127.0.0.1: bytes=32 time<1ms TTL=128

  Ping statistics for 127.0.0.1:
      Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
  Approximate round trip times in milli-seconds:
      Minimum = 0ms, Maximum = 0ms, Average = 0ms
  ```
  - Successo: `Reply from ...`, `Lost = 0 (0% loss)`, tempi di risposta `<1ms`.
  - Funziona con qualsiasi indirizzo nel blocco `127.0.0.0/8` (es. anche `ping 127.1.1.1`).

### 2. Connettività end-to-end: Ping all'IP vs Ping al nome

- **Obiettivo:** Isolare problemi di connettività IP da problemi di risoluzione DNS.
- **Comando:**
  ```text
  ping 10.10.10.1
  ping www.example.com
  ```
- **Output / Lettura:**
  - Tecnicamente il ping invia un pacchetto **ICMP *echo request*** e attende un **ICMP *echo reply***.
  - Messaggi di errore tipici: `Request timed out` (*Richiesta scaduta*) o `General failure` (*Errore generale*).
  - **Ping IP OK, Ping nome KO**: il problema risiede quasi certamente nel servizio **DNS**.
  - **Ping IP e nome entrambi OK, ma sito/servizio inaccessibile**: il problema è probabilmente a livello applicativo (es. servizio web bloccato o non avviato).
  - **Ping fallito verso host remoto**: eseguire `ping` verso il **default gateway**. Se funziona, la LAN locale è operativa; se fallisce, il problema è nella rete locale (cavo, switch, configurazione IP).

## ⚠️ Limiti, Note OS e Sicurezza

- **Requisiti / Differenze OS:** L'output mostrato è relativo a Windows (4 pacchetti da 32 byte, `TTL=128` per loopback).
- **Falsi Positivi / Negativi:** Un test di loopback positivo conferma solo la salute dello stack TCP/IP locale sull'host, non la connettività di rete esterna. Inoltre, un ping fallito **non** indica sempre assenza di connettività: firewall su sorgente, destinazione o router intermedi possono bloccare intenzionalmente le richieste echo ICMP per motivi di sicurezza, mentre i servizi applicativi (es. web) funzionano regolarmente.

## 🔗 Argomenti Correlati

- **Teoria:** [[indirizzi-ipv4-pubblici-privati-e-speciali]] · [[indirizzamento-ipv4-e-subnet-mask]] · [[dns-uri-url-urn]]
- **Playbook:** [[troubleshooting-connettivita-base]]
