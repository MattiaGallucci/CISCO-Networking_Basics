---
tags: [theory, networking, trasporto-porte]
aliases: [TCP, UDP, Transmission Control Protocol, User Datagram Protocol, ACK, Sequence Numbers]
standards: [TCP, UDP]
layers_ports: [L4]
date: 2026-12-27
---

# 📡 Protocolli di Trasporto: TCP e UDP

## 📖 Definizione e Ruolo

Il **Livello di Trasporto (L4)** scompone grandi blocchi di dati (es. pagine web, video) in **segmenti** più piccoli e gestibili per la trasmissione in rete. Opera principalmente attraverso due protocolli che offrono trade-off opposti tra **velocità/overhead** e **affidabilità**:

- **UDP (*User Datagram Protocol*)**: veloce e a basso overhead, senza garanzie di consegna.
- **TCP (*Transmission Control Protocol*)**: affidabile, ordinato e con conferme di ricezione.

## ⚙️ Meccanismo e Flusso

### UDP (User Datagram Protocol)
- Aggiunge all'header solo le informazioni minime: **porta sorgente** (generata casualmente dal client) e **porta di destinazione** (es. `53` per query DNS).
- Non verifica il destino dei pacchetti: se un pacchetto viene perso (*drop*) o arriva fuori sequenza, UDP **non** lo ritrasmette.
- **Motivazione**: nelle comunicazioni in tempo reale (VoIP, streaming video), attendere una ritrasmissione causerebbe ritardi ben più fastidiosi di una lieve perdita di dati.

### TCP (Transmission Control Protocol)
- Oltre alle porte sorgente e destinazione (es. `80` per HTTP), aggiunge due meccanismi fondamentali nell'header:
  - **Numeri di sequenza (*Sequence Numbers*)**: numerano progressivamente i segmenti per consentire al destinatario di riordinarli nell'ordine originale.
  - **Conferme di ricezione (*Acknowledgements — ACK*)**: il ricevente conferma la ricezione (es. "ricevuti 1, 2, 3; invia dal 4"); in assenza di ACK entro il timeout, il mittente ritrasmette automaticamente i segmenti mancanti.
- **Finestra di trasmissione dinamica**: su connessioni stabili invia molti pacchetti prima di richiedere un ACK; su connessioni inaffidabili (es. link satellitare) richiede ACK molto frequenti per ridurre ritrasmissioni massive.

## 📊 Parametri, Formati e Varianti

| Caratteristica | UDP | TCP |
| :--- | :--- | :--- |
| **Affidabilità** | Nessuna (no ritrasmissione, no riordino) | Alta (Sequence Numbers + ACK + ritrasmissione) |
| **Overhead** | Minimo | Significativo |
| **Velocità / Latenza** | Massima (ideale per tempo reale) | Più moderata (dipende dalla finestra e dagli ACK) |
| **Casi d'uso tipici** | Streaming video, VoIP, query DNS | Trasferimento file, email, transazioni bancarie, HTTP |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Monitoraggio connessioni TCP**: sessioni TCP inattese possono indicare intrusioni o malware; verificabili con [[netstat]].

## 🔗 Collegamenti

- **Utility:** [[netstat]]
- **Concetti correlati:** [[porte-e-socket]] · [[modello-osi]] · [[modello-tcp-ip]]
- **Playbook:** N/D
