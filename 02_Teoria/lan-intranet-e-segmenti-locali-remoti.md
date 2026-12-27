---
tags: [theory, networking, ip-routing-l3]
aliases: [LAN, Intranet, Segmento locale, Segmento remoto, QoS]
standards: [Ethernet]
layers_ports: [L2, L3]
date: 2026-12-27
---

# 📡 LAN, Intranet e Segmenti Locali vs Remoti

## 📖 Definizione e Ruolo

- **LAN (*Local Area Network*)**: singola rete locale o gruppo di reti locali interconnesse sotto il medesimo controllo amministrativo. Può estendersi da una casa/SOHO fino a centinaia di host distribuiti su più edifici, usando protocolli standard come **Ethernet** o wireless ad alte velocità.
- **Intranet**: LAN privata appartenente a un'organizzazione, progettata con barriere di sicurezza per essere accessibile esclusivamente a dipendenti o personale autorizzato.

## ⚙️ Meccanismo e Flusso

All'interno di una LAN aziendale si può scegliere se collocare tutti gli host in un **unico segmento locale** (unico dominio di broadcast L2) oppure suddividerli in **segmenti remoti** interconnessi da un dispositivo di distribuzione come un **router**.

## 📊 Parametri, Formati e Varianti

| Aspetto | Singolo Segmento Locale | Segmenti Remoti (con Router) |
| :--- | :--- | :--- |
| **Scenario ideale** | Reti piccole e semplici | Reti aziendali complesse e scalabili |
| **Vantaggi** | Configurazione semplice e costi ridotti; trasferimento diretto L2 più veloce (nessun routing intermedio); accesso condiviso immediato | Spezza i domini di broadcast; migliora le prestazioni di ogni segmento; maggiore sicurezza (macchine invisibili via broadcast agli altri segmenti); organizzazione logica più pulita |
| **Svantaggi** | Traffico broadcast "rumoroso" che congestiona la rete al crescere degli host; più difficile applicare policy **QoS** (*Quality of Service*) | Richiede routing al livello di distribuzione; il router introduce leggera latenza e richiede CPU; maggiore complessità amministrativa e costi hardware |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Trade-off prestazioni/sicurezza**: la segmentazione in reti remote aumenta la sicurezza e scala meglio al crescere degli host, accettando una lieve latenza introdotta dall'analisi L3 del router.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[routing-e-tabella-di-routing]] · [[domini-broadcast-e-subnetting]] · [[internet-e-classificazione-reti]]
- **Playbook:** N/D
