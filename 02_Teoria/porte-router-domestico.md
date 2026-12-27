---
tags: [theory, networking, wireless-soho]
aliases: [Porte router domestico, Porte LAN, Porta WAN, RJ-11, BNC]
standards: []
layers_ports: [L1, L2, L3]
date: 2026-12-27
---

# 📡 Porte dei Router Domestici e SOHO

## 📖 Definizione e Ruolo

I router utilizzati in ambienti domestici e piccoli uffici (SOHO) integrano funzionalità di instradamento, switching locale e spesso connettività wireless o modem. Presentano due categorie principali di interfacce fisiche per separare il traffico locale dal traffico esterno.

## ⚙️ Meccanismo e Flusso

- **Porte Ethernet (LAN)**: collegate allo **switch** integrato nel router. Tutti gli host connessi a queste porte risiedono sulla stessa rete locale.
- **Porta Internet (WAN)**: interfaccia di uplink dedicata alla connessione verso reti esterne. Il router la utilizza per separare il dominio locale dalla rete pubblica, collegandola tipicamente a un modem (cavo o DSL).
- **Modem integrato**: se il router integra già il modem, l'interfaccia fisica verso l'ISP varia in base alla tecnologia di accesso.

## 📊 Parametri, Formati e Varianti

| Interfaccia | Etichettatura Tipica | Funzione e Connettore |
| :--- | :--- | :--- |
| **Porte LAN** | `Ethernet` / `LAN` | Connessione degli host locali allo switch integrato tramite cavo patch Ethernet (RJ-45). |
| **Porta WAN** | `Internet` | Uplink verso modem esterno (cavo o DSL) o rete pubblica. |
| **Interfaccia modem integrato (Cavo)** | Coassiale | Terminale coassiale (tipo **BNC**) per connessioni via cavo. |
| **Interfaccia modem integrato (DSL)** | Telefonica | Porta **RJ-11** per linee telefoniche DSL. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Separazione fisica dei domini**: non collegare un PC destinato alla LAN alla porta `Internet` (WAN), riservata all'uplink verso il modem/ISP.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[isp-backbone-e-topologie-accesso]] · [[cavi-e-mezzi-trasmissivi-lan]] · [[tecnologie-accesso-internet]]
- **Playbook:** [[configurazione-iniziale-rete-domestica]]
