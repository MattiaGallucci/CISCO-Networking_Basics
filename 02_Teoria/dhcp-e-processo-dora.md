---
tags: [theory, networking, servizi-applicativi]
aliases: [DHCP, Processo DORA, Dynamic Host Configuration Protocol, DHCP lease, Assegnazione statica]
standards: [DHCP]
layers_ports: [L7]
date: 2026-12-27
---

# 📡 Indirizzamento Dinamico con DHCP e Processo DORA

## 📖 Definizione e Ruolo

Il **DHCP (*Dynamic Host Configuration Protocol*)** automatizza l'assegnazione di **indirizzo IPv4**, **subnet mask**, **default gateway** e altri parametri operativi ai client di rete. È lo standard preferenziale nelle reti enterprise e SOHO, dove l'assegnazione manuale risulterebbe impraticabile e soggetta a errori.

## ⚙️ Meccanismo e Flusso

### Meccanismo di *Leasing* (Noleggio)
L'indirizzo IP non viene assegnato in modo permanente all'host, ma concesso per un periodo limitato (*lease*). Se il dispositivo si disconnette, l'indirizzo viene rilasciato e reinserito nel pool del server per essere riassegnato a un nuovo client.

### Il processo DORA (4 messaggi sequenziali)
1. **DHCP Discover**: il client, privo di IP, invia un pacchetto in **broadcast** sull'intera rete locale per individuare un server DHCP disponibile, includendo il proprio **MAC address**.
2. **DHCP Offer**: i server DHCP che ricevono il Discover rispondono proponendo un indirizzo IP disponibile (es. `192.168.1.15`), la subnet mask e il default gateway.
3. **DHCP Request**: il client accetta un'offerta e invia una richiesta formale per confermare l'utilizzo di quello specifico indirizzo IP.
4. **DHCP Acknowledgement (ACK)**: il server finalizza la transazione confermando l'assegnazione e registra nella propria ***binding table*** l'associazione univoca tra l'indirizzo IP concesso e il **MAC address** dell'host.

## 📊 Parametri, Formati e Varianti

### Assegnazione statica vs dinamica (DHCP)

| Caratteristica | Assegnazione Statica | Assegnazione Dinamica (DHCP) |
| :--- | :--- | :--- |
| **Configurazione** | Manuale su ogni host (IP, subnet mask, gateway) | Automatica tramite server DHCP |
| **Casi d'uso** | Server di rete, stampanti e dispositivi che richiedono IP fisso | Client mobili, workstation, reti enterprise e SOHO |
| **Pro** | Controllo rigoroso, indirizzo fisso e permanente | Azzera il carico amministrativo e gli errori; riutilizzo IP tramite *leasing* |
| **Contro** | Dispendiosa, rischio errori di battitura e conflitti IP, nessun riutilizzo | N/D nella fonte |

### Tipologie di Server DHCP
- **Ambienti enterprise**: server dedicati con software demone DHCP (es. controller di dominio Windows o server Linux).
- **Reti SOHO**: funzione integrata nel **router wireless domestico**, che opera con un doppio ruolo:
  - **Client DHCP** sull'interfaccia **WAN** (riceve l'indirizzo pubblico dall'ISP).
  - **Server DHCP** sull'interfaccia **LAN** (distribuisce indirizzi IP privati ai dispositivi locali).

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Errori e conflitti**: l'assegnazione manuale aumenta il rischio di errori di battitura e conflitti IP; riservarla solo ai dispositivi che necessitano realmente di un indirizzo fisso.
- **Altre note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[indirizzamento-ipv4-e-subnet-mask]] · [[indirizzi-ipv4-pubblici-privati-e-speciali]] · [[domini-broadcast-e-subnetting]] · [[porte-router-domestico]]
- **Playbook:** [[configurazione-iniziale-rete-domestica]]
