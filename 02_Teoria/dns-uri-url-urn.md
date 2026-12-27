---
tags: [theory, networking, servizi-applicativi]
aliases: [DNS, Domain Name System, URI, URL, URN]
standards: [DNS, URI]
layers_ports: [L7, UDP/53, TCP/53]
date: 2026-12-27
---

# 📡 DNS, URI, URN e URL

## 📖 Definizione e Ruolo

Poiché router e switch inoltrano i pacchetti basandosi esclusivamente sugli indirizzi IP numerici, il **DNS (*Domain Name System*)** funge da "elenco telefonico" di Internet associando i nomi di dominio (*hostname*) ai rispettivi indirizzi IP.

Le risorse web e i servizi (come le API RESTful) sono invece identificati univocamente tramite un **URI (*Uniform Resource Identifier*)**.

## ⚙️ Meccanismo e Flusso

### Processo di risoluzione DNS (4 passaggi)
1. **Richiesta (*Query*)**: l'utente digita il nome di dominio nel browser; il sistema operativo invia una query DNS al server DNS configurato (spesso assegnato via DHCP).
2. **Ricerca**: il server DNS consulta il proprio database (o interroga gerarchicamente altri server DNS) e trova l'IP associato al dominio.
3. **Risposta**: il server DNS restituisce l'indirizzo IP all'host richiedente.
4. **Connessione**: l'host può ora aprire la connessione diretta (es. TCP porta `80` o `443`) verso il server di destinazione.

## 📊 Parametri, Formati e Varianti

### Specializzazioni di URI

| Acronimo | Significato | Funzione |
| :--- | :--- | :--- |
| **URN** | *Uniform Resource Name* | Identifica il *namespace* (nome della risorsa) senza specificare il protocollo per recuperarla. |
| **URL** | *Uniform Resource Locator* | Definisce l'esatta posizione di rete della risorsa includendo il meccanismo di accesso (es. `sftp://sftp.example.com`). |

### Componenti strutturali di un URI
- **Protocollo / Schema** (*protocol/scheme*): metodo di accesso (es. `HTTPS`, `FTP`, `SFTP`, `mailto`, `NNTP`).
- **Nome host** (*hostname*): indirizzo del server (es. `www.example.com`).
- **Percorso e nome file** (*path and file name*): directory e file richiesti (es. `/author/book.html`).
- **Frammento** (*fragment*): ancora interna a una sezione specifica (es. `#page155`).

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **N/D nella fonte**.

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[porte-e-socket]] · [[http-https-html]] · [[dhcp-e-processo-dora]]
- **Playbook:** N/D
