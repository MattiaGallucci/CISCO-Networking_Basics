---
tags: [moc, networking, ip-routing-l3]
date: 2026-12-27
---

# 🗺️ MOC - Indirizzamento e Routing

Indice dei concetti di Livello 3 (Rete / Internet): indirizzamento IPv4, subnet mask, reti logiche e instradamento.

## 📡 Teoria e Concetti (`02_Teoria/`)

- [[indirizzamento-ipv4-e-subnet-mask]] — Struttura a 32 bit (4 ottetti), notazione decimale puntata, porzione di rete/host, subnet mask e regole di comunicazione tra reti logiche.
- [[tipi-trasmissione-ipv4]] — Unicast, broadcast (diretto e limitato), multicast (`224.0.0.0`–`239.255.255.255`, OSPF `224.0.0.5`).
- [[indirizzi-ipv4-pubblici-privati-e-speciali]] — Blocchi RFC 1918, NAT, loopback (`127.0.0.0/8`), APIPA (`169.254.0.0/16`), IANA e i 5 RIR.
- [[indirizzamento-classful-e-classless]] — RFC 790, classi A–E, spreco della Classe A e passaggio all'indirizzamento classless.
- [[domini-broadcast-e-subnetting]] — Comportamento switch vs router sui broadcast, subnetting (`/16` → `/24`) e strategie di segmentazione.
- [[ipv6-coesistenza-e-transizione]] — Spazio IPv6 a 128 bit, ICMPv6, limiti NAT e tecniche di transizione (Dual Stack, Tunneling, NAT64).
- [[ipv6-formato-e-compressione]] — Notazione esadecimale in 8 *hextet* e regole ufficiali di compressione (omissione zeri iniziali e singolo `::`).
- [[default-gateway-e-boundary-router]] — *Binary ANDing*, vincolo di appartenenza alla stessa LAN (ARP) e doppio ruolo del router tra rete interna ed esterna.
- [[routing-e-tabella-di-routing]] — Decisioni L3 del router, *Layer 3 forwarding*, voci della tabella di routing (statiche/dinamiche, codice `C`) e *default route*.
- [[lan-intranet-e-segmenti-locali-remoti]] — Definizione di LAN e Intranet e trade-off tra singolo segmento locale e segmenti remoti separati da router.
