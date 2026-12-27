---
tags: [theory, networking, ip-routing-l3]
aliases: [Routing, Tabella di routing, Default Route, Gateway of last resort, Layer 3 forwarding]
standards: [IPv4, Ethernet, ARP]
layers_ports: [L2, L3]
date: 2026-12-27
---

# 📡 Instradamento (Routing) e Tabella di Routing

## 📖 Definizione e Ruolo

Il **routing** è il processo con cui un **router** (Livello 3 — Rete) determina il percorso migliore per raggiungere una rete IP di destinazione. A differenza degli switch (Livello 2, basati su indirizzi MAC), i router basano le decisioni di inoltro sugli **indirizzi IP**.

Ognuna delle interfacce di un router definisce un **dominio di broadcast autonomo** e una **rete IP distinta**. Suddividere una grande LAN tramite router è motivato da:

- **Limitazione del traffico di broadcast** (meno CPU e banda sprecate).
- **Sicurezza e controllo accessi** (isolamento tra reparti, es. Vendite vs Contabilità vs Gestione Rete).
- **Esigenze geografiche e logistiche** (piani o edifici diversi).

## ⚙️ Meccanismo e Flusso

### Inoltro di Livello 3 (*Layer 3 forwarding*)
Quando un host deve inviare un pacchetto a una rete remota:
1. L'host incapsula il pacchetto IP in un frame Ethernet destinato al MAC del proprio **default gateway** (vedi [[default-gateway-e-boundary-router]]).
2. Il router riceve il frame e lo **decapsula** (rimuove l'header di Livello 2).
3. Il router legge l'indirizzo **IP di destinazione** e analizza la porzione di rete.
4. Confronta la rete di destinazione con le reti memorizzate nella **tabella di routing** per scegliere l'interfaccia di uscita migliore.
5. Reincapsula il pacchetto IP in un nuovo frame di collegamento dati adatto al mezzo dell'interfaccia di uscita (anche non Ethernet) e lo inoltra verso la destinazione o il *next-hop*.

### Gestione dei broadcast
Se un host invia un pacchetto all'indirizzo di broadcast globale `255.255.255.255`, il router lo riceve ma, per impostazione predefinita, lo **scarta**, impedendo l'inondazione delle reti adiacenti.

## 📊 Parametri, Formati e Varianti

### Struttura e popolamento della tabella di routing
- Le tabelle di routing memorizzano solo gli **indirizzi delle reti** e il percorso migliore per raggiungerle, **non** i singoli host.
- **Modalità di inserimento**:
  - **Dinamica**: tramite protocolli di routing che scambiano informazioni tra router.
  - **Statica**: inserimento manuale da parte dell'amministratore.
- **Esempio di voce tipica**: tipo di connessione (`C` = rete direttamente connessa), indirizzo di rete (es. `10.0.0.0/8`), interfaccia di inoltro (es. `FastEthernet0/0`).
- **Rete sconosciuta e Default Route**: se una rete di destinazione non è presente in tabella, il router scarta il pacchetto (*drop*). Per evitarlo si configura una **route predefinita** (*default route* o *gateway of last resort*), che inoltra il traffico con destinazione ignota verso il router successivo (es. verso Internet).

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Errore di default gateway**: se il default gateway sull'host non è configurato o ha un IP errato, l'host non sa a chi consegnare i frame per reti remote e rimane isolato dalla comunicazione inter-rete.
- **Isolamento tra reparti**: la segmentazione L3 consente di impedire visibilità e accessi non autorizzati tra dipartimenti aziendali.

## 🔗 Collegamenti

- **Utility:** [[ping]]
- **Concetti correlati:** [[default-gateway-e-boundary-router]] · [[processo-arp]] · [[domini-broadcast-e-subnetting]] · [[lan-intranet-e-segmenti-locali-remoti]]
- **Playbook:** N/D
