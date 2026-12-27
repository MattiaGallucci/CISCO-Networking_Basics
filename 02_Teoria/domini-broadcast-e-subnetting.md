---
tags: [theory, networking, ip-routing-l3]
aliases: [Subnetting, Dominio di broadcast, Segmentazione di rete]
standards: [IPv4]
layers_ports: [L2, L3]
date: 2026-12-27
---

# 📡 Domini di Broadcast e Segmentazione (Subnetting)

## 📖 Definizione e Ruolo

Nelle reti LAN Ethernet, protocolli come **ARP** (risoluzione IPv4 → MAC a Livello 2) e **DHCP** (ricerca del server per assegnazione dinamica IP) utilizzano il traffico **broadcast**. L'insieme dei dispositivi che ricevono tali broadcast costituisce un **dominio di broadcast**.

Il **subnetting** è la tecnica che suddivide uno spazio di indirizzamento ampio in sottoreti (*subnet*) logiche più piccole per ridurre la dimensione dei domini di broadcast e migliorare prestazioni e sicurezza.

## ⚙️ Meccanismo e Flusso

- **Comportamento dei dispositivi di rete**:
  - Gli **switch** propagano i broadcast su tutte le interfacce tranne quella di origine.
  - I **router** **non** propagano i broadcast: ogni interfaccia del router delimita un dominio di broadcast di Livello 2.
- **Problema dei grandi domini di broadcast**: con centinaia di host su una singola LAN (es. 400 utenti), ogni NIC deve accettare ed elaborare tutto il traffico broadcast generato, degradando prestazioni di rete e dispositivi.
- **Soluzione tramite subnetting**: si altera la lunghezza del prefisso prendendo in prestito bit dalla porzione host per creare nuove reti logiche. Esempio: una rete `172.16.0.0/16` da 400 utenti viene segmentata in due sottoreti `172.16.0.0/24` e `172.16.1.0/24` da 200 utenti ciascuna separate da un router.

## 📊 Parametri, Formati e Varianti

### Strategie organizzative di segmentazione

| Strategia | Criterio | Esempio |
| :--- | :--- | :--- |
| **Per Posizione Geografica (*Location*)** | Separazione fisica di aree | Piani di un edificio o sedi aziendali diverse. |
| **Per Gruppo o Funzione (*Group/Function*)** | Isolamento per dipartimento | Amministrazione, Risorse Umane, Vendite. |
| **Per Tipologia di Dispositivo (*Device Type*)** | Separazione per ruolo hardware | Workstation, server, stampanti, IoT / telefoni IP. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Riduzione del traffico e prestazioni**: meno host per dominio di broadcast significa minore overhead di elaborazione sulle NIC.
- **Policy di sicurezza capillari**: la segmentazione permette di definire con precisione quali sottoreti possono comunicare tra loro.
- **Contenimento delle anomalie**: limita il raggio d'azione di traffico broadcast anomalo dovuto a configurazioni errate, guasti hardware/software o attacchi informatici.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[tipi-trasmissione-ipv4]] · [[indirizzamento-ipv4-e-subnet-mask]] · [[indirizzamento-classful-e-classless]]
- **Playbook:** N/D
