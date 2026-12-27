---
tags: [theory, networking, servizi-applicativi]
aliases: [HTTP, HTTPS, HTML, Hypertext Transfer Protocol]
standards: [HTTP, HTTPS, HTML]
layers_ports: [L7, TCP/80, TCP/443]
date: 2026-12-27
---

# 📡 HTTP, HTTPS e HTML

## 📖 Definizione e Ruolo

L'interazione web client-server si basa su due standard distinti:

- **HTTP (*Hypertext Transfer Protocol*)**: protocollo di rete che definisce le regole di comunicazione tra client (browser) e server web (es. Apache, IIS).
- **HTML (*HyperText Markup Language*)**: **non** è un protocollo di rete, ma un linguaggio di marcatura strutturale che istruisce il browser su come renderizzare visivamente la pagina (font, immagini, paragrafi).

## ⚙️ Meccanismo e Flusso

1. Il client risolve il nome di dominio tramite [[dns-uri-url-urn|DNS]].
2. Il browser apre una connessione TCP verso la porta standard del server web (`80` per HTTP, `443` per HTTPS).
3. Il server elabora la richiesta e restituisce il codice HTML della pagina, che il browser interpreta e visualizza (ispezionabile tramite "Visualizza sorgente pagina").

## 📊 Parametri, Formati e Varianti

| Protocollo | Porta Default | Sicurezza |
| :--- | :--- | :--- |
| **HTTP** | `TCP/80` | **In chiaro** (nessuna protezione). |
| **HTTPS** | `TCP/443` | **Crittografato** (protocolli di trasporto crittografici; prefisso `https://`). |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Rischio sniffing su HTTP**: HTTP trasmette i dati in chiaro senza protezione, rendendoli facilmente intercettabili da attaccanti.
- **Usare HTTPS**: per login, transazioni bancarie e qualsiasi dato sensibile, utilizzare **HTTPS (`TCP/443`)** per garantire **riservatezza e integrità**.

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[dns-uri-url-urn]] · [[porte-e-socket]] · [[tcp-e-udp]]
- **Playbook:** N/D
