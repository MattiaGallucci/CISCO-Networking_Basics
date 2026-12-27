---
tags: [theory, networking, fondamenti-media]
aliases: [Segnali elettrici, Segnali ottici, Segnali wireless, Mezzi trasmissivi]
standards: []
layers_ports: [L1]
date: 2026-12-27
---

# 📡 Metodi di Trasmissione dei Dati

## 📖 Definizione e Ruolo

Per viaggiare dalla sorgente alla destinazione attraverso l'infrastruttura di rete, i flussi di **bit** (vedi [[bit-byte-codifica-ascii]]) vengono modulati in segnali fisici idonei al **mezzo di trasmissione** attraversato.

## ⚙️ Meccanismo e Flusso

- I segnali sono sequenze di impulsi che percorrono l'infrastruttura di rete.
- Ogni volta che il mezzo trasmissivo cambia lungo il percorso, i segnali subiscono una **conversione fisica** per adattarsi alle proprietà del nuovo portante (es. passaggio da cavo in rame a fibra ottica o collegamento wireless).

## 📊 Parametri, Formati e Varianti

| Metodo di Propagazione | Mezzo Trasmissivo | Natura del Segnale |
| :--- | :--- | :--- |
| **Segnali elettrici** | Cavi in rame | Impulsi elettrici codificati sul portante metallico. |
| **Segnali ottici** | Fibra ottica | Impulsi luminosi guidati lungo la fibra. |
| **Segnali wireless** | Etere (senza collegamento fisico diretto) | Onde radio, microonde o infrarossi. |

Nell'infrastruttura globale di [[internet-e-classificazione-reti]] sono utilizzati anche collegamenti satellitari.

### Criteri di scelta del mezzo trasmissivo

In fase di progettazione di rete, la scelta del supporto fisico o wireless si basa su quattro criteri fondamentali:

1. **Distanza massima**: lunghezza raggiungibile dal segnale prima di degradarsi.
2. **Condizioni ambientali**: caratteristiche fisiche del luogo di installazione.
3. **Larghezza di banda**: quantità e velocità dei dati richiesti.
4. **Costi complessivi**: spesa per il materiale e per la posa dell'infrastruttura.

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Dipendenza dalle proprietà fisiche**: la capacità di trasporto (larghezza di banda) dipende direttamente dalle proprietà fisiche del mezzo e dalle tecnologie trasmissive impiegate (vedi [[bandwidth-throughput-latenza]]).
- **Altre note di sicurezza/limiti**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[bit-byte-codifica-ascii]] · [[bandwidth-throughput-latenza]] · [[internet-e-classificazione-reti]]
- **Playbook:** N/D
