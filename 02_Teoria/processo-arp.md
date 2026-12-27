---
tags: [theory, networking, switching-l2]
aliases: [ARP, Address Resolution Protocol, Tabella ARP, Neighbor Discovery, FF:FF:FF:FF:FF:FF]
standards: [ARP, Ethernet, IPv4, ICMPv6]
layers_ports: [L2, L3]
date: 2026-12-27
---

# 📡 Processo ARP e Risoluzione degli Indirizzi L2/L3

## 📖 Definizione e Ruolo

Su una rete LAN Ethernet ogni dispositivo utilizza due indirizzi primari:

- **Indirizzo fisico (MAC, Livello 2)**: usato per la consegna diretta tra schede di rete (**NIC**) sullo stesso segmento.
- **Indirizzo logico (IP, Livello 3)**: identifica origine e destinazione finale end-to-end, sia locale sia remota.

Il protocollo **ARP (*Address Resolution Protocol*)** risolve dinamicamente l'associazione tra un **indirizzo IPv4** noto e il corrispondente **indirizzo MAC** sulla stessa rete locale. In **IPv6**, la funzione equivalente è svolta da **Neighbor Discovery (ND)** di **ICMPv6**.

## ⚙️ Meccanismo e Flusso

### Destinazione locale vs remota (riscrittura L2)
- **Stessa rete locale**: l'indirizzo MAC di destinazione nel frame Ethernet coincide con il MAC della NIC del destinatario finale; IP sorgente e destinazione identificano i due host.
- **Rete remota**: l'host mittente imposta come MAC di destinazione il MAC dell'interfaccia locale del **default gateway** (router). A ogni passaggio intermedio (*hop*) tra router:
  - Gli **indirizzi IP** sorgente e destinazione rimangono **invariati**.
  - L'header **L2** viene decapsulato e **riscritto** (nuovo MAC sorgente = interfaccia di uscita del router; nuovo MAC destinazione = *next-hop* o host finale).

### Broadcast Ethernet e accettazione NIC
- Un **broadcast Ethernet** utilizza il MAC di destinazione `FF:FF:FF:FF:FF:FF` (**48 bit a `1`**).
- Lo **switch** effettua *flooding* su tutte le porte attive tranne quella di ingresso; il **router** riceve il frame ma **non** lo inoltra verso altre reti.
- La **NIC** di un host accetta un frame solo in due casi: MAC di destinazione uguale al proprio MAC hardware oppure MAC di broadcast.

### Le tre fasi del processo ARP
1. **Fase 1 — Richiesta in Broadcast (*ARP Request*)**: se l'associazione IPv4 → MAC non è già nella **tabella ARP** (cache locale), il mittente invia un frame broadcast (`FF:FF:FF:FF:FF:FF`) chiedendo quale host possieda quel determinato IPv4.
2. **Fase 2 — Confronto e Risposta (*ARP Reply*)**: tutti gli host del dominio di broadcast confrontano l'IPv4 richiesto con il proprio. Chi non corrisponde scarta silenziosamente il messaggio; solo l'host target risponde in **unicast** direttamente al MAC del mittente indicando il proprio MAC.
3. **Fase 3 — Memorizzazione**: il mittente salva l'associazione IPv4 ↔ MAC nella **tabella ARP** locale e invia i frame successivi direttamente in **unicast** senza ulteriori richieste ARP.

## 📊 Parametri, Formati e Varianti

| Elemento | Valore / Comportamento |
| :--- | :--- |
| **MAC Broadcast Ethernet** | `FF:FF:FF:FF:FF:FF` (48 bit a `1`) |
| **ARP Request** | Inviata in **broadcast** L2 |
| **ARP Reply** | Inviata in **unicast** L2 |
| **Equivalente IPv6** | **Neighbor Discovery (ND)** di ICMPv6 |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Requisito del dominio di broadcast**: poiché ARP si basa sul broadcast L2, tutti gli host IPv4 che devono risolvere direttamente i propri indirizzi devono appartenere allo stesso dominio di broadcast.
- **Dimensione dei domini**: in reti molto grandi il traffico broadcast ARP cresce proporzionalmente; segmentare la LAN tramite router/subnetting per evitare saturazione (vedi [[domini-broadcast-e-subnetting]]).

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[incapsulamento-e-frame-ethernet]] · [[switch-ethernet-e-tabella-mac]] · [[default-gateway-e-boundary-router]] · [[domini-broadcast-e-subnetting]]
- **Playbook:** N/D
