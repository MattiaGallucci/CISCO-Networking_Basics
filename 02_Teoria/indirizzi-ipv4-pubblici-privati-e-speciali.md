---
tags: [theory, networking, ip-routing-l3]
aliases: [RFC 1918, NAT, Loopback, APIPA, IANA, RIR]
standards: [RFC 1918, IPv4]
layers_ports: [L3]
date: 2026-12-27
---

# 📡 Indirizzi IPv4 Pubblici, Privati, Speciali e NAT

## 📖 Definizione e Ruolo

Gli **indirizzi IPv4 pubblici** sono univoci e instradabili globalmente su Internet tramite i router degli ISP. Per rallentare l'esaurimento dello spazio di indirizzamento, lo standard **RFC 1918** definisce i blocchi di **indirizzi privati**, utilizzabili esclusivamente per il traffico interno alle organizzazioni.

Alcuni blocchi ulteriori sono riservati per **usi speciali** (loopback e indirizzamento link-local/APIPA) e non possono essere assegnati in modo standard ai client.

## ⚙️ Meccanismo e Flusso

- **NAT (_Network Address Translation_)**: poiché gli indirizzi privati non sono instradabili su Internet, un dispositivo perimetrale (spesso un router) intercetta il traffico in uscita dalla intranet e traduce l'indirizzo IPv4 privato del mittente in un indirizzo pubblico valido prima di inoltrarlo verso l'ISP.
- **Loopback (`127.0.0.0/8`)**: usato dall'host per instradare il traffico internamente verso sé stesso e verificare lo stack TCP/IP locale (es. `ping 127.0.0.1`).
- **Link-Local / APIPA (`169.254.0.0/16`)**: _Automatic Private IP Addressing_ auto-assegnato dal sistema operativo (es. Windows) quando un client configurato in DHCP non riesce a raggiungere alcun server DHCP. Consente comunicazioni peer-to-peer basilari ma segnala tipicamente un'anomalia di rete.
- **Assegnazione globale (IANA e RIR)**: l'**IANA** (_Internet Assigned Numbers Authority_) gestisce lo spazio pubblico IPv4 e IPv6 e lo assegna a cinque **RIR** (_Regional Internet Registries_), che distribuiscono i blocchi agli ISP locali e alle grandi organizzazioni.

## 📊 Parametri, Formati e Varianti

### Blocchi privati (RFC 1918) e speciali

| Tipologia              | Prefisso CIDR    | Intervallo                        | Uso                                                       |
| :--------------------- | :--------------- | :-------------------------------- | :-------------------------------------------------------- |
| **Privato (RFC 1918)** | `10.0.0.0/8`     | `10.0.0.0` – `10.255.255.255`     | Grandissime infrastrutture (enterprise)                   |
| **Privato (RFC 1918)** | `172.16.0.0/12`  | `172.16.0.0` – `172.31.255.255`   | Reti interne aziendali/private                            |
| **Privato (RFC 1918)** | `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` | Reti domestiche/SOHO (tipicamente `/24`, 254 host validi) |
| **Loopback**           | `127.0.0.0/8`    | `127.0.0.0` – `127.255.255.255`   | Test locale stack TCP/IP (`127.0.0.1`)                    |
| **APIPA (Link-Local)** | `169.254.0.0/16` | `169.254.0.0` – `169.254.255.255` | Auto-assegnazione in assenza di server DHCP               |

### Flusso dettagliato di traduzione NAT (Esempio pratico)

Il router di confine mantiene una **tabella di traduzione NAT** che mappa gli IP privati interni con uno o più IP pubblici registrati. Esempio di comunicazione tra host locale `192.168.1.15` e server remoto `210.100.5.5` (IP pubblico NAT: `200.100.58.51`):

1. **Invio interno**: l'host invia il pacchetto (`src: 192.168.1.15`, `dst: 210.100.5.5`) al default gateway.
2. **Traduzione in uscita**: il router registra l'associazione nella tabella NAT, sostituisce l'IP sorgente privato con `200.100.58.51` (lasciando inalterata la destinazione) e inoltra su Internet.
3. **Risposta del server**: il server risponde con `src: 210.100.5.5`, `dst: 200.100.58.51`.
4. **Traduzione in ingresso**: il router consulta la tabella NAT e associa `200.100.58.51` alla sessione dell'host interno `192.168.1.15`.
5. **Consegna finale**: il router ripristina l'IP di destinazione in `192.168.1.15` e inoltra il pacchetto sulla LAN in modo trasparente.

### I cinque RIR (Regional Internet Registries)

| RIR          | Area di Competenza                    |
| :----------- | :------------------------------------ |
| **AfriNIC**  | Continente africano                   |
| **APNIC**    | Asia e regione del Pacifico           |
| **ARIN**     | Nord America                          |
| **LACNIC**   | America Latina e Caraibi              |
| **RIPE NCC** | Europa, Medio Oriente e Asia Centrale |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Diagnosi APIPA**: un indirizzo `169.254.x.x` indica tipicamente l'impossibilità di raggiungere il server DHCP (anomalia di rete da verificare).
- **Non instradabilità RFC 1918**: i pacchetti con IP privato non possono viaggiare su Internet senza traduzione tramite NAT.

## 🔗 Collegamenti

- **Utility:** [[ping]]
- **Concetti correlati:** [[indirizzamento-ipv4-e-subnet-mask]] · [[tipi-trasmissione-ipv4]] · [[indirizzamento-classful-e-classless]]
- **Playbook:** N/D
