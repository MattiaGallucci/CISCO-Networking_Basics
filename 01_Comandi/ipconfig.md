---
tags: [command, networking, troubleshooting]
aliases: [ipconfig /all, ipconfig /release, ipconfig /renew]
os_platform: "Windows"
layer_osi: "L3"
date: 2026-12-27
---

# 🖥️ ipconfig

## 📖 Descrizione e Funzionamento

Utility da riga di comando integrata in Windows utilizzata per visualizzare e gestire la configurazione IP corrente delle interfacce di rete (cablate e wireless), inclusi indirizzi IPv4/IPv6, subnet mask, default gateway, server DNS e lease DHCP.

## 💻 Sintassi Base

```text
ipconfig [/all | /release | /renew]
```

## 🚩 Opzioni e Parametri Principali

- *(nessuna opzione)* → **Output base:** Mostra indirizzo IPv4, subnet mask e default gateway per ogni scheda attiva.
- `/all` → **Output esteso:** Mostra anche MAC address (*Physical Address*), server DNS, server DHCP, date di acquisizione e scadenza del lease DHCP, IPv6 link-local e stato DHCP/autoconfigurazione.
- `/release` → **Rilascio DHCP:** Forza l'host a rilasciare l'attuale binding DHCP.
- `/renew` → **Rinnovo DHCP:** Invia una nuova richiesta in broadcast per ottenere parametri di configurazione aggiornati dal server DHCP.

## 🚀 Utilizzi Pratici e Lettura Output

### 1. Verifica configurazione IP di base

- **Obiettivo:** Controllare rapidamente IP, subnet mask, default gateway e stato del supporto fisico.
- **Comando:**
  ```text
  ipconfig
  ```
- **Output / Lettura:**
  ```text
  Ethernet adapter Ethernet:
     Media State . . . . . . . . . . . : Media disconnected
     Connection-specific DNS Suffix . :

  Wireless LAN adapter Wi-Fi:
     Connection-specific DNS Suffix . : lan
     Link-local IPv6 Address . . . . . : fe80::a1cc:4239:d3ab:2675%6
     IPv4 Address. . . . . . . . . . . : 10.10.10.130
     Subnet Mask . . . . . . . . . . . : 255.255.255.0
     Default Gateway . . . . . . . . . : 10.10.10.1
  ```
  - `Media disconnected` segnala che il cavo/collegamento fisico della scheda non è attivo.

### 2. Verifica dettagliata (MAC, DNS e DHCP)

- **Obiettivo:** Verificare la presenza di server DNS validi, server DHCP e durata del lease.
- **Comando:**
  ```text
  ipconfig /all
  ```
- **Output / Lettura:**
  - `Physical Address`: indirizzo MAC hardware della scheda di rete.
  - `DHCP Server` / `Lease Obtained` / `Lease Expires`: origine e scadenza dell'assegnazione dinamica.
  - `DNS Servers`: senza server DNS validi l'host non può tradurre nomi di dominio in indirizzi IP pur avendo connettività di rete.

### 3. Rilascio e rinnovo del lease DHCP

- **Obiettivo:** Ripristinare la connettività in presenza di informazioni IP obsolete o corrotte.
- **Comando:**
  ```text
  ipconfig /release
  ipconfig /renew
  ```
- **Output / Lettura:**
  - Se `/renew` restituisce nuovamente `IPv4 Address`, `Subnet Mask` e `Default Gateway`, il rinnovo ha avuto successo.
  - Se `/renew` fallisce, verificare innanzitutto il LED di link della NIC (connessione fisica allo switch), quindi il server DHCP o la rete intermedia.

## ⚠️ Limiti, Note OS e Sicurezza

- **Requisiti / Differenze OS:** Comando specifico di Windows; altri sistemi operativi usano utility equivalenti con sintassi leggermente diversa.
- **Falsi Positivi / Negativi:** Su interfacce scollegate (`/release` e `/renew`) il sistema riporta `No operation can be performed ... while it has its media disconnected`.

## 🔗 Argomenti Correlati

- **Teoria:** [[indirizzamento-ipv4-e-subnet-mask]] · [[dhcp-e-processo-dora]] · [[default-gateway-e-boundary-router]] · [[dns-uri-url-urn]]
- **Playbook:** [[troubleshooting-connettivita-base]]
