---
tags: [theory, networking, switching-l2]
aliases: [Switch Ethernet, MAC Address Table, Tabella MAC, Flooding, Unknown Unicast, Filtering]
standards: [Ethernet]
layers_ports: [L2]
date: 2026-12-27
---

# 📡 Funzionamento degli Switch Ethernet e Tabella MAC

## 📖 Definizione e Ruolo

Gli **switch Ethernet** operano al **Livello 2 (Data Link)** del modello [[modello-osi]] e prendono decisioni di inoltro basate esclusivamente sull'header del **frame Ethernet** (vedi [[incapsulamento-e-frame-ethernet]]). A differenza dei vecchi *hub*, lo switch mantiene una **MAC address table** (tabella degli indirizzi MAC) per instradare il traffico in modo selettivo e ottimizzare la banda locale.

## ⚙️ Meccanismo e Flusso

All'avvio, la tabella MAC dello switch è vuota. Per ogni frame in ingresso su una porta fisica, lo switch esegue due fasi:

### 1. Apprendimento (*Source MAC*)
- Lo switch esamina l'indirizzo **MAC sorgente** del frame.
- Se non è presente in tabella, lo registra associandolo alla porta di ingresso (es. `AA-AA` → `FastEthernet 0/1`).
- Le associazioni dinamiche restano tipicamente in cache per circa **5 minuti** prima di scadere.

### 2. Inoltro, Flooding e Filtraggio (*Destination MAC*)
- **Inoltro noto (Unicast / Filtering)**: se il MAC di destinazione è presente in tabella, lo switch inoltra il frame esclusivamente sulla porta associata (es. `FastEthernet 0/4`), riducendo traffico inutile e collisioni.
- **Unknown Unicast (Flooding)**: se il MAC di destinazione **non** è ancora in tabella, lo switch invia una copia del frame su **tutte le porte attive tranne quella di ingresso**.
- **Elaborazione sugli host**: tutte le NIC che ricevono il frame confrontano il proprio MAC hardware con quello di destinazione. Se non corrisponde, il frame viene ignorato e scartato (*drop*); solo il destinatario effettivo elabora il payload.
- **Apprendimento bidirezionale**: quando il destinatario risponde, lo switch apprende anche il suo MAC sorgente e la relativa porta; le comunicazioni successive tra i due host vengono filtrate e inoltrate solo tra le due porte coinvolte.

## 📊 Parametri, Formati e Varianti

| Comportamento | Condizione | Azione dello Switch |
| :--- | :--- | :--- |
| **Learning** | Source MAC assente in tabella | Associa `Source MAC` ↔ `porta di ingresso` (TTL tipico ~5 min). |
| **Flooding** (*Unknown Unicast*) | Destination MAC assente in tabella | Invia copia su tutte le porte attive eccetto la porta di ingresso. |
| **Filtering** (*Forwarding*) | Destination MAC presente in tabella | Inoltra il frame solo sulla porta di uscita associata. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Vantaggi rispetto all'hub**: l'inoltro selettivo in unicast tra le sole porte coinvolte migliora la sicurezza rispetto al broadcasting indifferenziato, ottimizza la banda locale ed evita collisioni.
- **Altre note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[incapsulamento-e-frame-ethernet]] · [[modello-osi]] · [[infrastruttura-e-dispositivi-rete]]
- **Playbook:** N/D
