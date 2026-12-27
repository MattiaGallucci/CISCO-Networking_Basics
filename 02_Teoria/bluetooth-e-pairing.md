---
tags: [theory, networking, wireless-soho]
aliases: [Bluetooth, Pairing Bluetooth, Tethering]
standards: []
layers_ports: [L1, L2]
date: 2026-12-27
---

# 📡 Connettività e Pairing Bluetooth

## 📖 Definizione e Ruolo

Il **Bluetooth** è una tecnologia wireless a corto raggio e a basso consumo energetico che consente di interconnettere in modo semplice, automatico ed efficiente fino a **8 dispositivi simultaneamente** senza richiedere infrastrutture di rete complesse.

## ⚙️ Meccanismo e Flusso

Il **pairing** (accoppiamento) è la procedura con cui due nodi Bluetooth negoziano una connessione sicura per condividere risorse:

1. **Modalità rilevabile**: il dispositivo target viene impostato in stato *discoverable* (o *visible*). In questo stato trasmette i propri parametri identificativi: nome, classe Bluetooth, servizi supportati e specifiche tecniche.
2. **Scansione**: il secondo dispositivo attiva la ricerca (*scan*) dei dispositivi rilevabili nelle vicinanze.
3. **Autenticazione**: il processo può richiedere l'inserimento di un **PIN** o di una **passkey** per verificare l'identità e autorizzare la connessione.
4. **Memorizzazione e riconnessione automatica**: una volta verificato il segreto, questo viene salvato nei servizi di pairing del sistema operativo, consentendo l'accoppiamento automatico e silente ogni volta che i due apparati rientrano nel raggio di copertura.

## 📊 Parametri, Formati e Varianti

- **Limite di dispositivi**: fino a **8 dispositivi simultaneamente**.
- **Casi d'uso principali**:
  - Auricolari vivavoce e speaker portatili
  - Sistemi stereo integrati per auto
  - Periferiche di input (mouse e tastiere)
  - **Tethering** (condivisione della connessione di rete verso altri host; implementabile in alternativa anche via **Wi-Fi** o cavo **USB**)

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Controllo dell'accoppiamento**: l'autenticazione tramite **PIN** o **passkey** protegge la negoziazione iniziale; mantenere il dispositivo in modalità *discoverable* solo quando necessario.
- **Altre note di sicurezza**: N/D nella fonte.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[tecnologie-wireless-mobili]] · [[wifi-configurazione-e-sicurezza-mobile]]
- **Playbook:** N/D
