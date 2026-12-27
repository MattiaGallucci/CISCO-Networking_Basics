---
tags: [moc, networking, troubleshooting]
date: 2026-12-27
---

# 🗺️ MOC - Troubleshooting

Indice delle utility diagnostiche e delle procedure di risoluzione dei problemi di rete.

## 🖥️ Comandi e Utility (`01_Comandi/`)

- [[ping]] — Verifica diagnostica dello stack TCP/IP locale (`127.0.0.1`), connettività end-to-end ICMP, isolamento DNS/gateway e opzioni avanzate Windows.
- [[ipconfig]] — Verifica configurazione IP locale su Windows, opzioni `/all`, `/release`, `/renew` e lettura output DNS/DHCP.
- [[tracert]] — Tracciamento del percorso (hop) verso una destinazione IP.
- [[nslookup]] — Interrogazione diretta del server DNS per la risoluzione di un dominio.

## 🧭 Playbook (`03_Playbook/`)

- [[troubleshooting-connettivita-base]] — Sequenza diagnostica multi-step: `ipconfig` → loopback → default gateway → IP vs DNS → `tracert`/`netstat`.
