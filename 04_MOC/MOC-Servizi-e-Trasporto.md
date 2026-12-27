---
tags: [moc, networking, servizi-applicativi]
date: 2026-12-27
---

# 🗺️ MOC - Servizi e Trasporto

Indice dei protocolli di trasporto, porte e servizi applicativi di rete (DHCP, DNS, HTTP, ecc.).

## 📡 Teoria e Concetti (`02_Teoria/`)

- [[dhcp-e-processo-dora]] — Assegnazione statica vs dinamica, *leasing*, server DHCP enterprise/SOHO (doppio ruolo WAN/LAN) e processo DORA.
- [[tcp-e-udp]] — Confronto tra UDP (basso overhead, tempo reale) e TCP (Sequence Numbers, ACK, finestra dinamica).
- [[porte-e-socket]] — Categorie di porte ICANN (1–65.535), tabella delle porte ben note (20–443), socket e coppie di socket.
- [[dns-uri-url-urn]] — Risoluzione DNS in 4 passaggi, URI/URN/URL e componenti strutturali.
- [[http-https-html]] — Confronto HTTP (TCP/80, in chiaro) vs HTTPS (TCP/443, crittografato) e ruolo del markup HTML.
- [[ftp-protocollo]] — Trasferimento file con doppia porta TCP/21 (controllo) e TCP/20 (dati), GUI e utente `anonymous`.
- [[telnet-vs-ssh]] — Emulazione terminale `vty`: rischi *plaintext* di Telnet (TCP/23) vs crittografia SSH (TCP/22).
- [[protocolli-email-smtp-pop3-imap4]] — Posta elettronica client/server con SMTP (TCP/25), POP3 (TCP/110) e IMAP4 (TCP/143).
- [[messaggistica-e-voip]] — Messaggistica istantanea, conversione voce/IP in VoIP e gateway verso PSTN.

## 🖥️ Comandi e Utility (`01_Comandi/`)

- [[netstat]] — Monitoraggio delle connessioni TCP attive, indirizzi/porte locali e remoti e opzione `-n` numerica.
