---
tags: [theory, networking, ip-routing-l3]
aliases: [Default Gateway, Gateway predefinito, Binary ANDing, Inside Network, Outside Network]
standards: [IPv4, ARP, DHCP]
layers_ports: [L2, L3]
date: 2026-12-27
---

# 📡 Default Gateway e Router come Confine di Rete

## 📖 Definizione e Ruolo

Un **default gateway** (gateway predefinito) è la "porta di uscita" che consente al traffico di lasciare la rete locale per essere inoltrato verso reti remote. Nelle reti moderne coincide con l'indirizzo IPv4 dell'interfaccia del **router** più vicina all'host sul percorso verso Internet.

Il router funge fisicamente e logicamente da confine (*boundary*) tra reti eterogenee: ogni sua interfaccia è connessa a un segmento separato e identifica la rete locale collegata.

## ⚙️ Meccanismo e Flusso

### Decisione locale vs remota (*Binary ANDing*)
1. Quando un host deve inviare un pacchetto, esegue un'operazione logica bit a bit (**binary ANDing**) confrontando la propria **subnet mask** con l'indirizzo IP di destinazione.
2. Se la destinazione risulta su una rete differente, l'host inoltra il pacchetto al proprio **default gateway**.

### Vincolo di appartenenza alla stessa rete
- L'indirizzo del default gateway **deve appartenere alla stessa rete locale dell'host** (es. per la rete `192.168.1.0/24`, il gateway non può essere `192.168.11.1`).
- In caso contrario, l'host non riesce a risolvere il **MAC address** del router tramite **ARP** e la comunicazione verso l'esterno fallisce.
- Sottoreti o dipartimenti diversi utilizzano interfacce e indirizzi di gateway differenti.

### Apprendimento dell'indirizzo del gateway
Gli host apprendono il default gateway tramite configurazione **statica** oppure dinamicamente via **DHCP** (vedi [[dhcp-e-processo-dora]]). Quando il router wireless domestico agisce da server DHCP, distribuisce ai client indirizzo IPv4, subnet mask e il proprio IP interno come default gateway.

## 📊 Parametri, Formati e Varianti

### Il router come confine (*Internal* vs *External*)

| Dominio | Ruolo DHCP del Router | Indirizzamento | Caratteristiche |
| :--- | :--- | :--- | :--- |
| **Rete Interna (*Internal/Inside*)** | **Server DHCP** | IPv4 **privati** (router tipicamente al primo IP utile, es. `192.168.1.1`) | Collega gli host LAN (Ethernet o wireless); nativamente invisibile e inaccessibile dall'esterno. |
| **Rete Esterna (*External/Outside*)** | **Client DHCP** | IPv4 **pubblico** assegnato dall'ISP | Collega il router all'infrastruttura dell'ISP per l'accesso a Internet. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Isolamento naturale della LAN**: l'uso di indirizzi IP privati sulla rete interna impedisce l'accesso diretto dall'esterno; la traduzione del traffico verso Internet è gestita dal [[indirizzi-ipv4-pubblici-privati-e-speciali|NAT]].

## 🔗 Collegamenti

- **Utility:** [[ping]]
- **Concetti correlati:** [[indirizzi-ipv4-pubblici-privati-e-speciali]] · [[dhcp-e-processo-dora]] · [[indirizzamento-ipv4-e-subnet-mask]] · [[porte-router-domestico]]
- **Playbook:** [[configurazione-iniziale-rete-domestica]]
