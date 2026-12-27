---
tags: [theory, networking, wireless-soho]
aliases: [Wi-Fi mobile, Sicurezza Wi-Fi, WPA2, SSID nascosto, VPN mobile]
standards: [WPA2]
layers_ports: [L1, L2]
date: 2026-12-27
---

# 📡 Configurazione e Sicurezza Wi-Fi su Dispositivi Mobili

## 📖 Definizione e Ruolo

La connessione alle reti **Wi-Fi** sui dispositivi mobili consente di operare localmente e verso Internet risparmiando batteria (le radio Wi-Fi assorbono meno delle radio cellulari) e preservando il piano dati mobile. Poiché l'accesso può avvenire su reti private o pubbliche (**hotspot**), è fondamentale applicare rigorose misure di sicurezza.

## ⚙️ Meccanismo e Flusso

- **Configurazione automatica**: sistemi operativi come **Android** e **Apple iOS** scansionano automaticamente l'etere per elencare le reti Wi-Fi disponibili. Il dispositivo gestisce autonomamente la riconnessione alle reti note.
- **Fallback dinamico**: in assenza di segnale Wi-Fi, il dispositivo esegue il passaggio automatico sulla rete dati cellulare.
- **Configurazione manuale (SSID non in broadcast)**: se l'**SSID** (nome della rete) non viene trasmesso in broadcast dal router, è necessario inserirlo manualmente con esattezza insieme alla **passphrase** per completare l'handshake.

## 📊 Parametri, Formati e Varianti

| Modalità di Connessione | Requisiti | Comportamento |
| :--- | :--- | :--- |
| **Rete con broadcast SSID** | Selezione dalla lista rilevata e inserimento credenziali (se protetta) | Scansione automatica, memorizzazione e riconnessione autonoma. |
| **Rete senza broadcast SSID** | Inserimento manuale esatto di SSID e passphrase | Richiede configurazione esplicita per completare l'handshake. |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Mai credenziali in chiaro**: non inviare credenziali di accesso in *plaintext*.
- **VPN per dati sensibili**: utilizzare una connessione **VPN** per proteggere il transito di dati sensibili.
- **Crittografia robusta**: utilizzare standard di crittografia **WPA2** o superiori.
- **Protezione reti domestiche**: abilitare e configurare correttamente le impostazioni di sicurezza sulle reti domestiche.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[tecnologie-wireless-mobili]] · [[bluetooth-e-pairing]] · [[isp-backbone-e-topologie-accesso]]
- **Playbook:** N/D
