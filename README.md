<div align="center">

# Dario Dabic

### Software Engineering · Systems Architecture · Product Design

Lugano, Switzerland

</div>

I design and build software for real-world operations, from product conception and architecture to implementation and production.

---

## <img src="assets/logos/pxnt.png" alt="" width="30" align="top"> PXNT — The infrastructure of real operations

**People, places, work and services, connected in real time.**

PXNT is the shared core behind three products. Each product keeps its own brand, customers and database; underneath, they run the same code. A fix or a feature is built once and reaches every product that uses it. · [pxnt.app](https://pxnt.app)

<p align="center">
  <img src="assets/pxnt/pxnt-home.webp" alt="pxnt.app" width="100%">
</p>

**AVGVSTVS — the operations engine.** Runs an organization's daily work: procedures opened as tasks and worked step by step, answers that open follow-up work, who works where and who is qualified, live risk on every task, problem and site, alerts and responses, handover between shifts.

**MERCVRIVS — the service network.** Carries work between organizations: a customer asks, providers offer on their storefronts, the visit is dispatched on the map, the crew does the job, the customer signs the proof, the bill follows.

## Products

| | Product | For | Runs on |
|---|---|---|---|
| <img src="assets/logos/mdxt.png" alt="" width="22"> | **MDXT** | Care homes, home care and practices: structure down to the bed, care record, care plans, rota, open seats, billing | AVGVSTVS |
| <img src="assets/logos/bbgi.png" alt="" width="22"> | **BBGI** | Multi-site operations worldwide: rounds, inspections, maintenance, a control room over every site | AVGVSTVS |
| <img src="assets/logos/ecpk.png" alt="" width="22"> | **ECPK** | Building services: owners and managers order work, providers are dispatched, the proof is signed on site | MERCVRIVS, crews on AVGVSTVS |

<p align="center">
  <img src="assets/mdxt-ops/mdxt-tour.webp" alt="MDXT: the patient record, the care plan, the month rota and the bills register" width="100%">
</p>
<p align="center"><sub><b>MDXT</b> — patient record, care plan, month rota, bills.</sub></p>

<p align="center">
  <img src="assets/bbgi-ops/bbgi-command-center.webp" alt="BBGI: sites and tasks ranked by live risk, with their trends" width="100%">
</p>
<p align="center"><sub><b>BBGI</b> — the command center: sites and tasks ranked by live risk.</sub></p>

<p align="center">
  <img src="assets/ecpk/ecpk-2-on-the-way.webp" alt="ECPK: the customer's order page, live" width="100%">
</p>
<p align="center"><sub><b>ECPK</b> — the customer's order page, live while the crew is on the way.</sub></p>

**MiniPlatform** — a standalone app for small businesses: customers, subscriptions, renewals, payments and bills.

> All demonstrations use fictional data.

---

## Architecture

```mermaid
flowchart TB
    subgraph PR["Products · own brand, customers, data"]
        direction LR
        MDXT["MDXT"]
        BBGI["BBGI"]
        ECPK["ECPK"]
    end
    OPS["Operations app<br/>one set of screens, configured per product"]
    subgraph SD["Two sides, meeting only through events"]
        direction LR
        AV["AVGVSTVS<br/>operations engine"]
        ME["MERCVRIVS<br/>service network"]
    end
    subgraph BASE["Shared base"]
        direction LR
        SH["Shared services<br/>sign-in · people & access · places<br/>resources · notifications · billing · audit"]
        KIT["Interface kit<br/>every screen, in each product's look"]
    end
    K["Kernel<br/>how every change is decided and committed"]

    MDXT --> OPS
    BBGI --> OPS
    OPS --> AV
    ECPK --> ME
    ECPK -. "crews' own work" .-> AV
    AV --> BASE
    ME --> BASE
    BASE --> K
```

Layers depend downward only, and the build checks it. Differences between products are settings, never forks: shared code never asks which product it runs in. Code is shared; customer data never is.

- **The engine decides, the product writes.** Every change is a pure decision (state and request in, next state or a refusal out), saved in one transaction together with its audit. Side effects leave only after the save.
- **The engine holds no data.** Each product meets the engine's contract over its own tables, proven by one shared test.
- **Time is an input.** The engine never reads the clock; the day follows the site's time zone. Same inputs, same answer.
- **Explainable risk.** Urgency and danger are read apart, a site's worst open issue sets its floor, and a routine task cannot climb to an emergency just by being late.
- **Conflicts are caught, not locked.** A second writer sees the new state instead of overwriting it.
- **AI proposes, a person decides.** AI is on or off per organization; signatures and completing work are never delegated to it.

## Technology

| Layer | Technologies |
|---|---|
| Web | TypeScript, Next.js, React, Tailwind CSS, shadcn/ui, TanStack Query, Zustand |
| API | Node.js, Fastify, tRPC, Socket.io |
| Data | PostgreSQL, Prisma, Redis, BullMQ |
| Sign-in | Own sign-in: passkeys (WebAuthn), two-factor, sessions and devices |
| Infrastructure | AWS (Amplify, EC2, RDS, S3, SES) |
| Quality | Vitest, Playwright, GitHub Actions, layer and vocabulary guards |
| Languages | English, Italian, German, French, Romansh |
