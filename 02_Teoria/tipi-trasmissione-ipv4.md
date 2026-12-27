---
tags: [theory, networking, ip-routing-l3]
aliases: [Unicast, Broadcast, Multicast, OSPF 224.0.0.5]
standards: [IPv4]
layers_ports: [L3]
date: 2026-12-27
---

# 📡 Tipi di Trasmissione IPv4 (Unicast, Broadcast, Multicast)

## 📖 Definizione e Ruolo

Nell'indirizzamento IPv4 esistono tre modalità principali di trasmissione dei pacchetti, distinte in base al numero di destinatari:

- **Unicast** (*one-to-one*): comunicazione uno-a-uno verso un singolo host.
- **Broadcast** (*one-to-all*): comunicazione uno-a-tutti verso ogni host sullo stesso segmento di rete (dominio di broadcast).
- **Multicast** (*one-to-many*): comunicazione uno-a-molti verso un gruppo selezionato di dispositivi iscritti.

## ⚙️ Meccanismo e Flusso

- **Unicast**: un pacchetto può essere originato solo da un nodo fisico specifico, quindi l'**indirizzo IP sorgente** deve essere sempre un indirizzo unicast, indipendentemente dal tipo di traffico generato (es. da `172.16.4.1` a `172.16.4.253`).
- **Broadcast**: tutti i bit della porzione host sono impostati a `1`. Esistono due varianti:
  - **Broadcast diretto**: inviato a tutti gli host di una specifica rete locale o remota (es. `172.16.4.255` per la rete `172.16.4.0/24`).
  - **Broadcast limitato**: inviato all'indirizzo globale `255.255.255.255`, inonda la sola rete locale del mittente.
  - Per impostazione predefinita, i **router** bloccano e non inoltrano il traffico broadcast. **IPv6** non supporta il broadcast.
- **Multicast**: gli host interessati (*client multicast*) si iscrivono al gruppo tramite protocolli specifici e processano sia il traffico destinato al proprio IP unicast sia quello del gruppo multicast. Esempio: i router **OSPF** comunicano tra loro sull'indirizzo multicast `224.0.0.5`; gli altri dispositivi ignorano tali pacchetti.

## 📊 Parametri, Formati e Varianti

| Tipo | Intervallo IPv4 | Esempio / Nota |
| :--- | :--- | :--- |
| **Unicast** | `1.1.1.1` – `223.255.255.255` | Alcune porzioni sono riservate per scopi speciali. |
| **Broadcast diretto** | Bit porzione host tutti a `1` | Es. `172.16.4.255` per `172.16.4.0/24`. |
| **Broadcast limitato** | `255.255.255.255` | Inonda la rete locale del mittente. |
| **Multicast** | `224.0.0.0` – `239.255.255.255` | Es. `224.0.0.5` riservato ai router OSPF. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Impatto prestazionale del broadcast**: poiché ogni host del segmento deve accogliere ed elaborare ogni pacchetto broadcast, volumi elevati degradano le prestazioni; occorre segmentare la rete per ridurre i domini di broadcast (vedi [[domini-broadcast-e-subnetting]]).
- **Vantaggio del multicast**: riduce il traffico superfluo rispetto al broadcast, raggiungendo solo gli host interessati.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[indirizzamento-ipv4-e-subnet-mask]] · [[domini-broadcast-e-subnetting]] · [[indirizzi-ipv4-pubblici-privati-e-speciali]]
- **Playbook:** N/D
