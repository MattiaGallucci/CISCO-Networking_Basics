---
tags: [theory, networking, fondamenti-media]
aliases: [Bandwidth, Larghezza di banda, Throughput, Latenza, Collo di bottiglia]
standards: []
layers_ports: [L1]
date: 2026-12-27
---

# 📡 Larghezza di Banda, Throughput e Latenza

## 📖 Definizione e Ruolo

Le prestazioni di una connessione di rete vengono descritte da tre metriche distinte:

- **Larghezza di banda (Bandwidth)**: capacità teorica di un mezzo fisico di trasportare dati in un dato lasso di tempo, determinata dalle proprietà fisiche del mezzo e dalle tecnologie trasmissive in uso.
- **Throughput**: misura del trasferimento **effettivo** dei bit sul mezzo in un dato periodo di tempo.
- **Latenza**: tempo totale (inclusi i ritardi di elaborazione) necessario ai dati per viaggiare dalla sorgente alla destinazione.

## ⚙️ Meccanismo e Flusso

- **Scarto tra teorico ed effettivo**: il throughput reale è tipicamente inferiore alla larghezza di banda nominale a causa del volume e della natura del traffico e della latenza.
- **Inclusione dell'overhead**: il throughput conteggia l'intero volume di bit trasmessi, includendo l'**overhead di rete** (es. messaggi di controllo traffico e correzione errori), senza distinguere i dati utili (**payload**) destinati alle applicazioni utente.
- **Collo di bottiglia della rete (Bottleneck)**: in un percorso end-to-end composto da più segmenti, il throughput complessivo non può mai superare la velocità del collegamento più lento lungo l'intero percorso logico. Anche se la maggior parte della rete supporta capacità elevate, un singolo link lento degrada le prestazioni totali (valore tipicamente rilevato dai test di velocità online).

## 📊 Parametri, Formati e Varianti

L'unità fondamentale per misurare la larghezza di banda è il **bps** (bit per secondo):

| Unità | Nome | Equivalenza |
| :--- | :--- | :--- |
| **bps** | bit per secondo | Unità base |
| **Kbps** | kilobit per secondo | `10³ bps` |
| **Mbps** | megabit per secondo | `10⁶ bps` |
| **Gbps** | gigabit per secondo | `10⁹ bps` |
| **Tbps** | terabit per secondo | `10¹² bps` |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Applicazioni ad alto traffico**: servizi come streaming e gaming online richiedono connessioni veloci, con adeguato throughput effettivo e bassa latenza.
- **Interpretazione degli speed test**: i comuni test di velocità online riflettono il limite imposto dal segmento più lento (collo di bottiglia) lungo il percorso.
- **Altre note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[bit-byte-codifica-ascii]] · [[metodi-trasmissione-dati]] · [[internet-e-classificazione-reti]] · [[ecosistema-dispositivi-iot]]
- **Playbook:** N/D
