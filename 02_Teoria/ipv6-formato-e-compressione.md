---
tags: [theory, networking, ip-routing-l3]
aliases: [Formato IPv6, Compressione IPv6, Hextet, Doppio due punti]
standards: [IPv6]
layers_ports: [L3]
date: 2026-12-27
---

# 📡 Formato e Regole di Compressione IPv6

## 📖 Definizione e Ruolo

Gli indirizzi **IPv6** sono lunghi **128 bit** e vengono rappresentati in notazione **esadecimale** (base 16: cifre `0–9` e lettere `A–F`), **non *case-sensitive*** (maiuscole e minuscole sono equivalenti).

Il formato preferito esplicita tutte le **32 cifre esadecimali** suddivise in **8 segmenti** separati da due punti (`x:x:x:x:x:x:x:x`). Ogni segmento da **16 bit** (4 cifre esadecimali) è ufficiosamente chiamato ***hextet*** (sestetto).

## ⚙️ Meccanismo e Flusso

Per semplificare la scrittura e la lettura degli indirizzi IPv6 si applicano due regole ufficiali di compressione:

### Regola 1: Omissione degli zeri iniziali
- È possibile omettere gli zeri posizionati **all'inizio** di qualsiasi *hextet* (es. `0010` → `10`).
- **Vincolo:** rimuovere solo gli zeri iniziali, **mai** quelli finali o intermedi, altrimenti non sarebbe possibile ricostruire univocamente l'indirizzo originale.

### Regola 2: Il doppio due punti (`::`)
- Qualsiasi stringa contigua di uno o più *hextet* composti da soli zeri può essere sostituita con `::`.
- **Eccezione critica:** il simbolo `::` può essere usato **una sola volta** in un singolo indirizzo; un doppio utilizzo renderebbe ambiguo il numero di zeri omessi in ciascuna posizione.
- **Best practice:** se ci sono più sequenze separate di *hextet* a zero, applicare `::` alla sequenza **più lunga** (oppure alla **prima** in caso di parità di lunghezza), e usare solo la Regola 1 per le sequenze rimanenti.

## 📊 Parametri, Formati e Varianti

| Proprietà | Valore |
| :--- | :--- |
| **Lunghezza indirizzo** | `128 bit` |
| **Base numerica** | Esadecimale (`0–9`, `A–F`), *case-insensitive* |
| **Formato preferito** | `32` cifre esadecimali in `8` *hextet* da `16 bit` (`x:x:x:x:x:x:x:x`) |
| **Esempio Regola 1** | `0010` → `10` |
| **Limite Regola 2** | `::` utilizzabile massimo **1 volta** per indirizzo |

## 🛡️ Sicurezza, Limiti e Buone Pratiche

- **Evitare ambiguità**: rispettare sempre il limite di un solo `::` per indirizzo e non omettere mai gli zeri intermedi o finali all'interno di un *hextet*.

## 🔗 Collegamenti

- **Utility:** N/D
- **Concetti correlati:** [[ipv6-coesistenza-e-transizione]] · [[indirizzamento-ipv4-e-subnet-mask]]
- **Playbook:** N/D
