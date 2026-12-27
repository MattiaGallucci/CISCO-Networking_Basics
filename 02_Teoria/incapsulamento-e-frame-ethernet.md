---
tags: [theory, networking, switching-l2]
aliases: [Frame Ethernet, Incapsulamento, Decapsulamento, FCS, SFD, Preamble]
standards: [Ethernet]
layers_ports: [L2]
date: 2026-12-27
---

# 📡 Incapsulamento e Struttura del Frame Ethernet

## 📖 Definizione e Ruolo

L'**incapsulamento** (*encapsulation*) è il processo di inserimento di un formato di messaggio all'interno di un altro prima della trasmissione; l'host destinatario esegue il processo inverso, chiamato **decapsulamento** (*de-encapsulation*).

Nelle reti locali **Ethernet**, i dati vengono inseriti in una struttura chiamata **frame**, che fornisce l'indirizzamento di livello 2 necessario alla consegna tra schede di rete (**NIC**) sullo stesso segmento. Eventuali anomalie di formattazione del frame causano il *drop* del pacchetto o il fallimento dell'elaborazione finale.

## ⚙️ Meccanismo e Flusso

- Ogni messaggio viene incapsulato nel **frame Ethernet** dal mittente.
- Il livello Ethernet è **agnostico** rispetto al contenuto del payload: si limita a trasportarlo da una NIC all'altra senza ispezionare i dati di livello superiore (es. IP, TCP, HTTP).
- In coda al frame, il campo **FCS** consente al ricevente di rilevare errori o corruzioni avvenuti durante la trasmissione.

## 📊 Parametri, Formati e Varianti

Campi sequenziali del **frame Ethernet** (ogni dimensione in byte equivale a `byte × 8` bit):

| Campo | Funzione |
| :--- | :--- |
| **Preamble** (*Preambolo*) | Sincronizza il clock della NIC ricevente con il flusso di bit in arrivo. |
| **SFD** (*Start Frame Delimiter*) | Segnala alla NIC ricevente la fine del preambolo e l'inizio effettivo del frame. |
| **Destination MAC Address** | Indirizzo hardware (MAC) del nodo destinatario sulla rete locale. |
| **Source MAC Address** | Indirizzo hardware (MAC) della NIC sorgente che ha originato il frame. |
| **Length / Type** | Duplice funzione: indica la lunghezza (in byte) del payload dati oppure il protocollo di livello superiore incapsulato (es. IPv4 o IPv6). |
| **Data** (*Payload*) | Carico utile incapsulato (pacchetti di rete, segmenti di trasporto, dati applicativi). |
| **FCS** (*Frame Check Sequence*) | Sequenza di controllo in coda al frame per il rilevamento di errori/corruzioni in trasmissione. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Controllo integrità**: il campo FCS permette di individuare frame corrotti durante il transito; formattazioni anomale portano allo scarto (*drop*) del frame.
- **Altre note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[protocolli-e-standard-di-rete]] · [[switch-ethernet-e-tabella-mac]] · [[modello-osi]]
- **Playbook:** N/D
