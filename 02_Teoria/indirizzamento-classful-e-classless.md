---
tags: [theory, networking, ip-routing-l3]
aliases: [Classful, Classless, Classe A, Classe B, Classe C, RFC 790]
standards: [RFC 790, IPv4]
layers_ports: [L3]
date: 2026-12-27
---

# 📡 Indirizzamento Legacy Classful e Classless

## 📖 Definizione e Ruolo

Originariamente, come definito nello standard [RFC 790](https://tools.ietf.org/html/rfc790), l'allocazione degli indirizzi **IPv4** seguiva un'architettura rigida basata su classi fisse (**classful**). Negli anni '90 tale approccio è stato definitivamente deprecato a favore dell'indirizzamento **classless** (senza classi), che assegna maschere di sottorete personalizzate in base al reale numero di host necessari.

## ⚙️ Meccanismo e Flusso

- **Inefficienza del modello classful**: la rigida suddivisione in classi causava enormi sprechi; le sole reti di Classe A monopolizzavano il **50%** dello spazio IPv4, lasciando milioni di indirizzi inutilizzati.
- **Passaggio a classless**: consente di adattare la lunghezza del prefisso di rete al fabbisogno effettivo e giustificato di host, ottimizzando lo spazio di indirizzamento disponibile.

## 📊 Parametri, Formati e Varianti

| Classe | Intervallo di Rete | Capacità Host / Destinazione |
| :--- | :--- | :--- |
| **Classe A** | `0.0.0.0/8` – `127.0.0.0/8` | Oltre 16 milioni di host per singola rete. |
| **Classe B** | `128.0.0.0/16` – `191.255.0.0/16` | Circa 65.000 host disponibili per rete. |
| **Classe C** | `192.0.0.0/24` – `223.255.255.0/24` | Limite massimo di 254 host per rete. |
| **Classe D** | N/D nel dettaglio | Riservata al **multicast** (vedi [[tipi-trasmissione-ipv4]]). |
| **Classe E** | N/D nel dettaglio | Scopi sperimentali. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Deprecazione**: l'indirizzamento classful non deve più essere utilizzato per nuove allocazioni; impiegare l'approccio **classless** con subnetting mirato (vedi [[domini-broadcast-e-subnetting]]).

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[indirizzamento-ipv4-e-subnet-mask]] · [[domini-broadcast-e-subnetting]] · [[indirizzi-ipv4-pubblici-privati-e-speciali]]
- **Playbook:** N/D
