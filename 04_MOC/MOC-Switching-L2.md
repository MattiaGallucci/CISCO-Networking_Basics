---
tags: [moc, networking, switching-l2]
date: 2026-12-27
---

# 🗺️ MOC - Switching L2

Indice dei concetti di Livello 2 (Data Link): incapsulamento, struttura del frame Ethernet, switch e apprendimento della tabella MAC.

## 📡 Teoria e Concetti (`02_Teoria/`)

- [[incapsulamento-e-frame-ethernet]] — Incapsulamento/decapsulamento e campi sequenziali del frame Ethernet (Preamble, SFD, MAC, Length/Type, Data, FCS).
- [[switch-ethernet-e-tabella-mac]] — Apprendimento Source MAC (cache ~5 min), flooding per Unknown Unicast e filtraggio del traffico unicast.
- [[processo-arp]] — Risoluzione dinamica IPv4 → MAC in 3 fasi (Request broadcast, Reply unicast, cache ARP), riscrittura L2 tra router e ND su IPv6.
