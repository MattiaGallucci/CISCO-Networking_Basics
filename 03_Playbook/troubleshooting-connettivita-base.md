---
tags: [playbook, networking, troubleshooting]
prerequisites: [Accesso CLI all'host, Scheda di rete installata]
date: 2026-12-27
---

# 🧭 Troubleshooting di Connettività di Base

## 📋 Obiettivo e Prerequisiti

- **Scopo:** Isolare progressivamente un problema di connettività di rete distinguendo tra guasto fisico/locale, errore di configurazione IP/DHCP, guasto del default gateway, problema DNS, blocco ICMP da firewall o problema applicativo.
- **Prerequisiti:** Accesso alla riga di comando (CLI) dell'host interessato.

## 🔄 Sequenza Operativa

### Fase 1: Verifica della configurazione IP locale

- **Riferimento:** [[ipconfig]] · [[dhcp-e-processo-dora]]
- **Azione / Verifica:**
  1. Eseguire `ipconfig` (o `ipconfig /all` su Windows) per controllare stato fisico (`Media disconnected`?), indirizzo IPv4, subnet mask, default gateway, server DNS e lease DHCP.
  2. Se i parametri IP sono obsoleti o corrotti con DHCP attivo, eseguire `ipconfig /release` seguito da `ipconfig /renew`.
  3. Se `/renew` fallisce, controllare il LED di link della NIC (connessione allo switch), quindi il server DHCP o la rete intermedia.

### Fase 2: Verifica dello stack TCP/IP locale

- **Riferimento:** [[ping]] · [[indirizzi-ipv4-pubblici-privati-e-speciali]]
- **Azione / Verifica:**
  1. Eseguire `ping 127.0.0.1`. Un esito positivo conferma il funzionamento dello stack TCP/IP locale sull'host.

### Fase 3: Isolamento rete locale vs percorso remoto

- **Riferimento:** [[ping]] · [[default-gateway-e-boundary-router]]
- **Azione / Verifica:**
  1. Eseguire `ping <default-gateway>`.
  2. **Se fallisce:** il problema è interno alla LAN locale (cavo scollegato, switch guasto, configurazione IP errata).
  3. **Se ha successo:** la LAN locale è operativa; il problema risiede lungo il percorso remoto o sull'host di destinazione.

### Fase 4: Isolamento IP vs DNS e verifica falsi negativi

- **Riferimento:** [[ping]] · [[dns-uri-url-urn]] · [[nslookup]]
- **Azione / Verifica:**
  1. Confrontare `ping <indirizzo-ip-remoto>` e `ping <nome-dominio>`.
  2. **Ping IP OK, Ping nome KO:** il problema risiede nel servizio **DNS** (eventualmente verificare con [[nslookup]]).
  3. **Entrambi OK, servizio inaccessibile:** problema probabilmente **applicativo** sul server di destinazione (es. servizio web fermo o bloccato).
  4. **Ping fallito:** considerare possibili **falsi negativi** causati da firewall che bloccano ICMP *echo request*.

### Fase 5: Approfondimento percorso e connessioni attive

- **Riferimento:** [[tracert]] · [[netstat]]
- **Azione / Verifica:**
  1. Se necessario, tracciare gli hop intermedi verso la destinazione con [[tracert]].
  2. Verificare porte e sessioni di trasporto attive sull'host con [[netstat]] (`netstat -n`).

## 🔗 Riferimenti

- **Utility:** [[ipconfig]] · [[ping]] · [[tracert]] · [[nslookup]] · [[netstat]]
- **Teoria:** [[indirizzamento-ipv4-e-subnet-mask]] · [[dhcp-e-processo-dora]] · [[default-gateway-e-boundary-router]] · [[dns-uri-url-urn]] · [[routing-e-tabella-di-routing]]
