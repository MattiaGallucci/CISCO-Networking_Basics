---
tags: [theory, networking, trasporto-porte]
aliases: [Numeri di porta, Socket, Socket pair, Well-Known Ports, ICANN]
standards: [TCP, UDP, ICANN]
layers_ports: [L4]
date: 2026-12-27
---

# 📡 Numeri di Porta, Socket e Coppie di Socket

## 📖 Definizione e Ruolo

Quando un messaggio viene trasportato tramite [[tcp-e-udp|TCP o UDP]], i protocolli e servizi applicativi sono identificati univocamente da un **numero di porta** (da `1` a `65.535`), assegnato e gestito dall'**ICANN** (*Internet Corporation for Assigned Names and Numbers*). Ogni segmento L4 contiene sempre sia una **porta di origine** sia una **porta di destinazione**.

La combinazione di indirizzo IP e numero di porta forma un **socket** (es. `192.168.1.5:1099`), che identifica inequivocabilmente un processo su un host.

## ⚙️ Meccanismo e Flusso

- **Lato server**: alle applicazioni server è assegnata una porta di ascolto standard nota ai client (es. `80` per HTTP).
- **Lato client**: la porta di origine viene generata dinamicamente e casualmente all'avvio della sessione (es. `5305`).
- **Inversione in risposta**: quando il server risponde, inverte le porte (sorgente `80` → destinazione `5305`), consentendo all'host di mantenere aperte più applicazioni contemporaneamente (es. browser sulla porta `5305` e FTP sulla `5307`).
- **Coppia di socket (*socket pair*)**: l'unione di socket client e socket server (es. `192.168.1.5:1099 , 192.168.1.7:80`) isola e distingue ogni singola conversazione, fungendo da "indirizzo di ritorno" preciso per il multiplexing applicativo.

## 📊 Parametri, Formati e Varianti

### Categorie di porte (ICANN)

| Categoria | Intervallo | Uso Tipico |
| :--- | :--- | :--- |
| **Porte ben note (*Well-Known Ports*)** | `1` – `1023` | Applicazioni comuni e servizi lato server (es. HTTP, FTP, SMTP). |
| **Porte registrate** | `1024` – `49151` | Sorgente o destinazione; registrabili per applicazioni specifiche. |
| **Porte private o dinamiche** | `49152` – `65535` | Usate dai sistemi operativi client come porte sorgente dinamiche. |

### Porte ben note più comuni

| Porta | Trasporto | Protocollo Applicativo |
| :--- | :--- | :--- |
| **20** | TCP | FTP — Dati |
| **21** | TCP | FTP — Controllo |
| **22** | TCP | Secure Shell (SSH) |
| **23** | TCP | Telnet |
| **25** | TCP | SMTP (Simple Mail Transfer Protocol) |
| **53** | UDP, TCP | DNS (UDP per query client, TCP per sincronizzazione tra server) |
| **67** | UDP | DHCP — Server |
| **68** | UDP | DHCP — Client |
| **69** | UDP | TFTP (Trivial File Transfer Protocol) |
| **80** | TCP | HTTP |
| **110** | TCP | POP3 |
| **143** | TCP | IMAP |
| **161** | UDP | SNMP |
| **443** | TCP | HTTPS |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Verifica porte in ascolto e sessioni attive**: usare [[netstat]] (`netstat -n`) per ispezionare socket locali, remoti e stati TCP.

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[tcp-e-udp]] · [[dhcp-e-processo-dora]]
- **Playbook:** N/D
