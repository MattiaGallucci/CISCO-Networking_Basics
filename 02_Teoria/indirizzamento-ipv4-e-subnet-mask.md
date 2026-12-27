---
tags: [theory, networking, ip-routing-l3]
aliases: [IPv4, Subnet mask, Ottetti, Notazione decimale puntata, Reti logiche]
standards: [IPv4]
layers_ports: [L3]
date: 2026-12-27
---

# 📡 Indirizzamento IPv4 e Subnet Mask

## 📖 Definizione e Ruolo

Ogni **host** (workstation, server, stampante di rete, telefono IP) o interfaccia di un **router** che partecipa a una LAN o a Internet necessita di un indirizzo **IPv4** univoco (localmente nella subnet e globalmente per il traffico remoto). Ogni pacchetto instradato contiene l'indirizzo IPv4 **sorgente** e quello di **destinazione**.

L'indirizzo IPv4 ha una struttura **gerarchica** divisa in due porzioni logiche:

- **Porzione di rete (*network*)**: identifica la rete logica di appartenenza (consente ai router di mappare solo le reti anziché ogni singolo host globale).
- **Porzione di host**: identifica univocamente lo specifico dispositivo all'interno della rete.

## ⚙️ Meccanismo e Flusso

- **Conversione binaria → decimale puntata (*dotted-decimal notation*)**:
  - A livello hardware, un indirizzo IPv4 è una sequenza binaria di **32 bit** (es. `11010001101001011100100000000001`).
  - I 32 bit sono raggruppati in **4 ottetti** da 8 bit ciascuno.
  - Ogni ottetto viene convertito in valore decimale e separato da un punto (nell'esempio: `209.165.200.1`).
- **Identificazione di rete e host tramite Subnet Mask**:
  - Il protocollo IP usa la **subnet mask** per distinguere la porzione di rete da quella di host.
  - Esempio: con indirizzo `192.168.5.11` e subnet mask `255.255.255.0`, i primi tre ottetti (`192.168.5`) identificano la rete logica e l'ultimo ottetto (`11`) identifica il singolo host.
- **Regole di comunicazione tra reti logiche**:
  - Per comunicare **direttamente** sulla stessa LAN, due dispositivi devono avere la **stessa porzione di rete** e una **porzione di host univoca**.
  - Più reti logiche possono coesistere sullo stesso switch (es. `192.168.3.x` e `192.168.2.x`), ma non comunicano direttamente tra loro.
  - Per scambiare traffico tra reti logiche diverse è sempre necessario attraversare un **router**.

## 📊 Parametri, Formati e Varianti

| Parametro | Valore / Struttura |
| :--- | :--- |
| **Lunghezza IPv4** | `32 bit` (`4 ottetti` × `8 bit`) |
| **Notazione** | Decimale puntata (*dotted-decimal notation*, es. `209.165.200.1`) |
| **Esempio rete/host** | `192.168.5.11` con mask `255.255.255.0` → Rete `192.168.5`, Host `11` |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Univocità degli indirizzi**: assegnare porzioni di host rigorosamente univoche all'interno della stessa subnet per evitare conflitti logici.
- **Spostamento tra reparti/sottoreti**: spostare fisicamente un host su una rete logica diversa senza aggiornarne l'indirizzo IP causa isolamento logico del dispositivo.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[modello-osi]] · [[modello-tcp-ip]] · [[infrastruttura-e-dispositivi-rete]]
- **Playbook:** [[configurazione-iniziale-rete-domestica]]
