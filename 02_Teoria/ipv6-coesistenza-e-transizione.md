---
tags: [theory, networking, ip-routing-l3]
aliases: [IPv6, Transizione IPv4 IPv6, Dual Stack, Tunneling, NAT64, ICMPv6]
standards: [IPv6]
layers_ports: [L3]
date: 2026-12-27
---

# 📡 IPv6: Necessità, Coesistenza e Tecniche di Transizione

## 📖 Definizione e Ruolo

L'esaurimento dello spazio di indirizzamento **IPv4** ha reso necessaria la transizione a **IPv6**, che espande lo spazio a **128 bit** (circa **340 undecilioni** di indirizzi). Oltre alla dimensione, IPv6 introduce miglioramenti come **ICMPv6** (risoluzione e autoconfigurazione avanzate). La spinta principale alla sua adozione deriva dalla proliferazione dei dispositivi mobili e dell'**IoT**.

## ⚙️ Meccanismo e Flusso

Poiché la migrazione verso una comunicazione nativa IPv6 end-to-end richiede anni, la coesistenza tra IPv4 e IPv6 si appoggia su tre tecniche principali:

- **Dual Stack**: i dispositivi eseguono simultaneamente entrambi gli stack di protocollo (IPv4 e IPv6) sullo stesso segmento di rete, garantendo connettività nativa verso entrambe le reti.
- **Tunneling**: un pacchetto IPv6 viene incapsulato all'interno di un pacchetto IPv4, permettendo al traffico IPv6 di attraversare infrastrutture che supportano ancora solo IPv4.
- **Traduzione (NAT64)**: traduce dinamicamente un pacchetto IPv6 in IPv4 (e viceversa), consentendo la comunicazione tra nodi che operano su protocolli di livello 3 differenti.

## 📊 Parametri, Formati e Varianti

| Tecnica | Meccanismo | Scopo |
| :--- | :--- | :--- |
| **Dual Stack** | Doppio stack IPv4 + IPv6 attivo | Connettività nativa simultanea su entrambe le reti. |
| **Tunneling** | Incapsulamento IPv6 in pacchetto IPv4 | Attraversamento di backbone/reti esclusivamente IPv4. |
| **NAT64** | Traduzione dinamica IPv6 ↔ IPv4 | Comunicazione diretta tra host IPv6-only e IPv4-only. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Limiti del NAT in IPv4**: sebbene il NAT abbia rallentato l'esaurimento di IPv4 (vedi [[indirizzi-ipv4-pubblici-privati-e-speciali]]), introduce latenza e ostacola le comunicazioni *peer-to-peer*.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[ipv6-formato-e-compressione]] · [[indirizzi-ipv4-pubblici-privati-e-speciali]] · [[ecosistema-dispositivi-iot]]
- **Playbook:** N/D
