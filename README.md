# Salvatore Clemenza

**Ingegnere full-stack + IoT — porto l'AI in produzione, dal firmware al cloud.**

Sono partito dai problemi reali, in campo. Ho imparato a ripararli, misurarli, automatizzarli — oggi li risolvo con software, IoT e AI. Cinque sistemi in esercizio lo dimostrano: alcuni girano in campo da due anni, con rete instabile e sensori economici.

Vengo dal campo, non dal codice: potatura → riparazione hardware → e-commerce → logistica → IoT → integrazione AI. Ogni tappa mi ha avvicinato al punto dove i problemi reali si risolvono davvero.

**Portfolio completo → [salvoclemenza.dev](https://salvoclemenza.dev)**

## Cosa ho costruito

- **[Madonnina / SAIA](https://salvoclemenza.dev/progetti/madonnina)** — impianto irriguo IoT in produzione 24/7 dal 2024: 10 centraline, 35 settori, 3 pompe. Firmware Arduino → MQTT → cloud → dashboard, lì dove la rete cade e i sensori costano poco.
- **[Tracciabilità alimentare](https://salvoclemenza.dev/progetti/tracciabilita)** — un grafo dei lotti su un Google Sheet da 15.000 righe: da un lotto sospetto trova i lotti collegati e i clienti esposti.
- **[Progetto esterno · cliente riservato](https://salvoclemenza.dev/progetti/progetto-esterno)** — 5 bug strutturali nella libreria TinyGSM, trovati leggendo ~30.000 righe di sorgente. Da fix-on-fix giornaliero a 60 giorni di stabilità.
- **[Agenda team sviluppo](https://salvoclemenza.dev/progetti/agenda)** — gestionale interno con scrittura DB propose-then-apply via Claude Code: 4 ruoli, Postgres + RLS, viewer Next.js. Risultato verificato: −33,5% di backlog fantasma.
- **[IWA](https://salvoclemenza.dev/progetti/iwa)** — chatbot RAG in produzione: pipeline a 3 agenti (router → knowledge → responder), 260+ chunk indicizzati, installer pensato per un team non tecnico.

## Stack che uso ogni giorno

```
firmware/embedded   Arduino · Edge Control nRF52840 · ESP32 · SIM7080G · TinyGSM · MQTT · 4G Cat-M / NB-IoT / LoRaWAN
cloud/dati          Node-RED · Docker · Hetzner · PostgreSQL · Supabase · InfluxDB · ChromaDB
backend             Python (uv) · FastAPI · Flask · TypeScript · Next.js · Express · Drizzle ORM
frontend/3d         Astro · React 19 · Vite · Tailwind · Three.js / R3F · Capacitor (PWA mobile)
ai/agenti           Anthropic SDK · Claude Code (skill, agenti, hook, eval auto-migliorante) · MCP · RAG
```

## Come lavoro

Quando 4 fix consecutivi in 4 giorni non hanno fatto convergere il firmware di un cliente al limite della copertura cellulare, ho fermato il pattern fix-on-fix e ho letto tutto: il manuale del modem SIM7080G (379 pagine), TinyGSM, PubSubClient — circa 30.000 righe. Sono usciti 5 bug strutturali che dai log non si vedevano: gestione del contesto PDP, falsi positivi nel check di connessione, race condition nelle sentinelle MQTT. Dopo il fix il sistema regge.

Tre regole che ne derivano:

- **Un ADR per ogni decisione architetturale.** Il "perché" finisce nei `docs/decisions.md` del progetto, non nella memoria di chi l'ha scritto.
- **Propose-then-apply sui sistemi critici.** Su database e configurazioni in produzione: propongo, l'umano conferma, poi applico — con audit trail che permette il rollback.
- **Semplifico quando sul campo diventa ingestibile.** Un sistema "elegante" che si rompe al limite della rete vale meno di uno "noioso" che si recupera da solo.

## Contatti

- Portfolio — [salvoclemenza.dev](https://salvoclemenza.dev)
- LinkedIn — [salvatore-clemenza-iot](https://www.linkedin.com/in/salvatore-clemenza-iot)
- Email — salvo@salvoclemenza.dev
- Scordia (CT) · presenza regolare in Veneto · disponibile a trasferimento

<details>
<summary>Trivia tecnica</summary>

- 200+ ore di volo certificate (drone EASA Open A1/A3), usate per lo scouting degli impianti
- 10 centraline IoT in produzione, alcune al limite della rete da due anni senza interventi manuali
- Restauro di moto storiche (dal 2022) — la mia palestra di diagnostica fisica
- Stampa 3D parametrica con Klipper su Raspberry Pi
- Trading volumetrico / order flow come curiosità tecnica

</details>
