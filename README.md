# Salvatore Clemenza

**English** · [Italiano](#italiano)

**Full-stack + IoT engineer — I bring AI into production, from firmware to the cloud.**

I started from real problems, in the field. I learned to fix them, measure them, automate them — today I solve them with software, IoT and AI. Five systems in production prove it: some have been running in the field since 2024, on unstable networks and cheap sensors.

I come from the field, not from code: pruning → hardware repair → e-commerce → logistics → IoT → AI integration. Every step brought me closer to where real problems actually get solved.

**Full portfolio → [salvoclemenza.dev](https://salvoclemenza.dev)**

## What I've built

- **[Madonnina / SAIA](https://salvoclemenza.dev/progetti/madonnina)** — IoT irrigation system, in production 24/7 since 2024: 10 field units, 35 zones, 3 pumps. Arduino firmware → MQTT → cloud → dashboard, exactly where the network drops and sensors are cheap.
- **[Food traceability](https://salvoclemenza.dev/progetti/tracciabilita)** — a batch graph over a 15,000-row Google Sheet: starting from a suspect lot, it finds the linked lots and the exposed customers.
- **[External project · confidential client](https://salvoclemenza.dev/progetti/progetto-esterno)** — 5 structural problems in how the firmware drove the cellular modem and MQTT (TinyGSM, PubSubClient), found by reading ~30,000 lines of source. From daily fix-on-fix to 60 days of stability. One of them is in [a public write-up](https://github.com/salvoclemenza-hub/tinygsm-sim7080-multi-imsi-notes).
- **[Dev-team agenda](https://salvoclemenza.dev/progetti/agenda)** — internal tool with propose-then-apply database writes via Claude Code: 4 roles, Postgres + RLS, Next.js viewer. Verified result: −33.5% phantom backlog.
- **[IWA](https://salvoclemenza.dev/progetti/iwa)** — RAG chatbot in production: 3-agent pipeline (router → knowledge → responder), 260+ indexed chunks, an installer built for a non-technical team.

## Stack I use daily

```
firmware/embedded   Arduino · Edge Control nRF52840 · ESP32 · SIM7080G · TinyGSM · MQTT · 4G Cat-M / NB-IoT / LoRaWAN
cloud/data          Node-RED · Docker · Hetzner · PostgreSQL · Supabase · InfluxDB · ChromaDB
backend             Python (uv) · FastAPI · Flask · TypeScript · Next.js · Express · Drizzle ORM
frontend/3d         Astro · React 19 · Vite · Tailwind · Three.js / R3F · Capacitor (mobile PWA)
ai/agents           Anthropic SDK · Claude Code (custom skills, agents, hooks, self-improving evals) · MCP · RAG
```

## How I work

When 4 consecutive fixes over 4 days failed to stabilize a client's firmware at the edge of cellular coverage, I stopped the fix-on-fix loop and read everything: the SIM7080G modem manual (379 pages), TinyGSM, PubSubClient — about 30,000 lines. Five structural problems surfaced in how the firmware used them, invisible in the logs: PDP context handling, false positives in the connection check, race conditions in the MQTT sentinels. After the fix, the system holds.

Three rules that follow from it:

- **One ADR per architectural decision.** The "why" goes into the project's `docs/decisions.md`, not into the memory of whoever wrote it.
- **Propose-then-apply on critical systems.** For production databases and configs: I propose, a human confirms, then I apply — with an audit trail that allows rollback.
- **Simplify when it gets unmanageable in the field.** An "elegant" system that breaks at the network edge is worth less than a "boring" one that recovers on its own.

## Contacts

- Portfolio — [salvoclemenza.dev](https://salvoclemenza.dev)
- LinkedIn — [salvatore-clemenza-iot](https://www.linkedin.com/in/salvatore-clemenza-iot)
- Email — salvo@salvoclemenza.dev
- Scordia (CT), Italy · regularly in the Veneto region · open to relocation

<details>
<summary>Technical trivia</summary>

- 200+ certified flight hours (EASA drone, Open A1/A3), used for scouting sites
- 10 IoT field units in production, some at the network edge since 2024 with no manual intervention
- Restoring vintage motorcycles (since 2022) — my physical-diagnostics gym
- Parametric 3D printing with Klipper on Raspberry Pi
- Volumetric / order-flow trading as a technical curiosity

</details>

---

## Italiano

[English](#salvatore-clemenza) · **Italiano**

**Sviluppatore full-stack + IoT — porto l'AI in produzione, dal firmware al cloud.**

Sono partito dai problemi reali, in campo. Ho imparato a ripararli, misurarli, automatizzarli — oggi li risolvo con software, IoT e AI. Cinque sistemi in esercizio lo dimostrano: alcuni girano in campo dal 2024, con rete instabile e sensori economici.

Vengo dal campo, non dal codice: potatura → riparazione hardware → e-commerce → logistica → IoT → integrazione AI. Ogni tappa mi ha avvicinato al punto dove i problemi reali si risolvono davvero.

**Portfolio completo → [salvoclemenza.dev](https://salvoclemenza.dev)**

### Cosa ho costruito

- **[Madonnina / SAIA](https://salvoclemenza.dev/progetti/madonnina)** — impianto irriguo IoT in produzione 24/7 dal 2024: 10 centraline, 35 settori, 3 pompe. Firmware Arduino → MQTT → cloud → dashboard, lì dove la rete cade e i sensori costano poco.
- **[Tracciabilità alimentare](https://salvoclemenza.dev/progetti/tracciabilita)** — un grafo dei lotti su un Google Sheet da 15.000 righe: da un lotto sospetto trova i lotti collegati e i clienti esposti.
- **[Progetto esterno · cliente riservato](https://salvoclemenza.dev/progetti/progetto-esterno)** — 5 problemi strutturali nel modo in cui il firmware pilotava modem cellulare e MQTT (TinyGSM, PubSubClient), trovati leggendo ~30.000 righe di sorgente. Da fix-on-fix giornaliero a 60 giorni di stabilità. Uno è raccontato in [una nota pubblica](https://github.com/salvoclemenza-hub/tinygsm-sim7080-multi-imsi-notes).
- **[Agenda team sviluppo](https://salvoclemenza.dev/progetti/agenda)** — gestionale interno con scrittura DB propose-then-apply via Claude Code: 4 ruoli, Postgres + RLS, viewer Next.js. Risultato verificato: −33,5% di backlog fantasma.
- **[IWA](https://salvoclemenza.dev/progetti/iwa)** — chatbot RAG in produzione: pipeline a 3 agenti (router → knowledge → responder), 260+ chunk indicizzati, installer pensato per un team non tecnico.

### Stack che uso ogni giorno

```
firmware/embedded   Arduino · Edge Control nRF52840 · ESP32 · SIM7080G · TinyGSM · MQTT · 4G Cat-M / NB-IoT / LoRaWAN
cloud/dati          Node-RED · Docker · Hetzner · PostgreSQL · Supabase · InfluxDB · ChromaDB
backend             Python (uv) · FastAPI · Flask · TypeScript · Next.js · Express · Drizzle ORM
frontend/3d         Astro · React 19 · Vite · Tailwind · Three.js / R3F · Capacitor (PWA mobile)
ai/agenti           Anthropic SDK · Claude Code (skill, agenti, hook, eval auto-migliorante) · MCP · RAG
```

### Come lavoro

Quando 4 fix consecutivi in 4 giorni non hanno fatto convergere il firmware di un cliente al limite della copertura cellulare, ho fermato il pattern fix-on-fix e ho letto tutto: il manuale del modem SIM7080G (379 pagine), TinyGSM, PubSubClient — circa 30.000 righe. Sono usciti 5 problemi strutturali nel modo in cui il firmware le usava, invisibili nei log: gestione del contesto PDP, falsi positivi nel check di connessione, race condition nelle sentinelle MQTT. Dopo il fix il sistema regge.

Tre regole che ne derivano:

- **Un ADR per ogni decisione architetturale.** Il "perché" finisce nei `docs/decisions.md` del progetto, non nella memoria di chi l'ha scritto.
- **Propose-then-apply sui sistemi critici.** Su database e configurazioni in produzione: propongo, l'umano conferma, poi applico — con audit trail che permette il rollback.
- **Semplifico quando sul campo diventa ingestibile.** Un sistema "elegante" che si rompe al limite della rete vale meno di uno "noioso" che si recupera da solo.

### Contatti

- Portfolio — [salvoclemenza.dev](https://salvoclemenza.dev)
- LinkedIn — [salvatore-clemenza-iot](https://www.linkedin.com/in/salvatore-clemenza-iot)
- Email — salvo@salvoclemenza.dev
- Scordia (CT) · presenza regolare in Veneto · disponibile a trasferimento

<details>
<summary>Trivia tecnica</summary>

- 200+ ore di volo certificate (drone EASA Open A1/A3), usate per lo scouting degli impianti
- 10 centraline IoT in produzione, alcune al limite della rete dal 2024 senza interventi manuali
- Restauro di moto storiche (dal 2022) — la mia palestra di diagnostica fisica
- Stampa 3D parametrica con Klipper su Raspberry Pi
- Trading volumetrico / order flow come curiosità tecnica

</details>
