---
tags: [playbook, networking, wireless-soho]
prerequisites: [Router domestico/SOHO, Cavo patch Ethernet, Accesso a modem o linea ISP]
date: 2026-12-27
---

# 🧭 Configurazione Iniziale di una Rete Domestica (SOHO)

## 📋 Obiettivo e Prerequisiti

- **Scopo:** Collegare fisicamente un router domestico/SOHO, ottenere un indirizzo IP sull'host di amministrazione e configurare in modo sicuro i parametri wireless di base.
- **Prerequisiti:** Router domestico/SOHO, cavo patch Ethernet (preferibile per la prima configurazione), eventuale modem esterno (cavo o DSL).

## 🔄 Sequenza Operativa

### Fase 1: Collegamento fisico (LAN e WAN)

- **Riferimento:** [[porte-router-domestico]] · [[cavi-e-mezzi-trasmissivi-lan]]
- **Azione / Verifica:**
  1. Collegare il PC con un cavo patch Ethernet a una porta **LAN** (`Ethernet`) del router. **Non** utilizzare la porta `Internet` (WAN). (Se non è disponibile un host cablato, preconfigurare il client wireless.)
  2. Collegare la porta `Internet` (WAN) al modem (cavo o DSL). Se il router integra già il modem, collegare la linea ISP al terminale coassiale (tipo **BNC**) per cavo o alla porta **RJ-11** per DSL.
  3. Verificare il link fisico tramite i **LED** della scheda di rete dell'host.

### Fase 2: Configurazione IP dell'host di amministrazione

- **Riferimento:** [[infrastruttura-e-dispositivi-rete]]
- **Azione / Verifica:**
  1. Verificare che l'host ottenga dinamicamente un indirizzo IP dal **server DHCP** integrato nel router.
  2. Se DHCP non è disponibile, configurare manualmente sull'host: **indirizzo IP**, **subnet mask**, **default gateway** e server **DNS**.

### Fase 3: Pianificazione e configurazione wireless

- **Riferimento:** [[standard-ieee-80211-e-parametri-wireless]] · [[wifi-configurazione-e-sicurezza-mobile]]
- **Azione / Verifica:**
  1. Scegliere un **SSID** (max 32 caratteri *case-sensitive*) che **non** contenga marca o modello del router.
  2. Impostare **Network Mode** in base ai dispositivi da supportare (standard singolo moderno per massimo throughput; **Mixed Mode** solo se servono client legacy).
  3. Impostare **Standard Channel** (usare `Auto` per selezionare automaticamente il canale meno soggetto a interferenze).
  4. Abilitare crittografia robusta (non fare affidamento sulla sola disabilitazione dell'SSID Broadcast).
  5. Se necessario, attivare una **rete Guest** dedicata per isolare dispositivi non attendibili dalla LAN principale.

## 🔗 Riferimenti

- **Utility:** N/D
- **Teoria:** [[porte-router-domestico]] · [[cavi-e-mezzi-trasmissivi-lan]] · [[standard-ieee-80211-e-parametri-wireless]] · [[wifi-configurazione-e-sicurezza-mobile]]
