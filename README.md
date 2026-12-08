<div align="center">

# Dario Dabic

### Software Engineering · Systems Architecture · Product Design

Lugano, Switzerland

</div>

I design and build software for real-world operations, from product conception and architecture to implementation and production.

---

## <img src="assets/logos/pxnt.png" alt="" width="30" align="top"> PXNT — The infrastructure of real operations

**People, places, work and services, connected in real time.**

PXNT is one kernel that every product installs. MDXT, ECPK and pxnt.app run the same packages, from one versioned release, with the same screens and the same server side. A product is an install plus its configuration: its look, words, domain modules and database. A change built in the kernel reaches every product. · [pxnt.app](https://pxnt.app)

<p align="center">
  <img src="assets/pxnt/pxnt-home.webp" alt="pxnt.app" width="100%">
</p>

**AVGVSTVS — the operations engine.** Runs an organization's daily work: procedures opened as tasks and worked step by step, answers that open follow-up work, who works where and who is qualified, live risk on every task, problem and site, alerts and responses, handover between shifts.

**MERCVRIVS — the service network.** Carries work between organizations: a customer asks, providers offer on their storefronts, the visit is dispatched on the map, the crew does the job, the customer signs the proof, the bill follows.

**The bridge** joins the two: an accepted order becomes a task on a crew member's shift in AVGVSTVS, and the signed task is the order's proof.

## Products

| | Product | For | Runs on |
|---|---|---|---|
| <img src="assets/logos/mdxt.png" alt="" width="22"> | **MDXT** | Care homes, home care and practices: structure down to the bed, care record, care plans, rota, open seats, billing | Operations app · AVGVSTVS |
| <img src="assets/logos/bbgi.png" alt="" width="22"> | **BBGI** | Multi-site operations worldwide: rounds, inspections, maintenance, a control room over every site | Moving onto the operations app |
| <img src="assets/logos/ecpk.png" alt="" width="22"> | **ECPK** | Building services: owners and managers order work, providers are dispatched, the proof is signed on site | Network app · MERCVRIVS, operations app for the crews, joined by the bridge |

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
    MDXT["MDXT<br/>care"]
    BBGI["BBGI<br/>multi-site operations"]
    PXNT["pxnt.app<br/>console · demo · library"]
    ECPK["ECPK<br/>building services"]

    OPS["Operations app<br/>cockpit · Command · procedures · rota"]
    BR["Bridge<br/>an order becomes a task"]
    NET["Network app<br/>storefronts · orders · dispatch"]

    AV["AVGVSTVS<br/>operations engine"]
    BASE["Shared modules<br/>sign-in · access · places · resources · services<br/>billing · notifications · realtime · AI · audit<br/>+ interface kit, in each product's look"]
    ME["MERCVRIVS<br/>service network"]

    K["Kernel<br/>how every change is decided and committed"]

    MDXT --> OPS
    BBGI -. "moving over" .-> OPS
    PXNT -. "demo" .-> OPS
    PXNT -. "demo" .-> NET
    ECPK --> BR
    ECPK --> NET
    ECPK --> OPS
    OPS --> AV
    BR --> AV
    BR --> ME
    NET --> ME
    OPS --> BASE
    NET --> BASE
    AV --> K
    BASE --> K
    ME --> K
```

The kernel holds about 90 packages, released together under one version. Products pin a release and take the next one on purpose; the same change then lands in MDXT, ECPK and pxnt.app. Layers depend downward only, AVGVSTVS and MERCVRIVS never import each other (only the bridge sees both), and the build checks these lanes. Differences between products are settings, never forks: shared code never asks which product it runs in. Code is shared; customer data never is.

- **The engine decides, the product writes.** Every change is a pure decision (state and request in, next state or a refusal out), saved in one transaction together with its audit. Side effects leave only after the save.
- **The engine holds no data.** Each product meets the engine's contract over its own tables, proven by one shared test.
- **Time is an input.** The engine never reads the clock; the day follows the site's time zone. Same inputs, same answer.
- **Explainable risk.** Urgency and danger are read apart, a site's worst open issue sets its floor, and a routine task cannot climb to an emergency just by being late.
- **Conflicts are caught, not locked.** A second writer sees the new state instead of overwriting it.
- **AI proposes, a person decides.** AI is on or off per organization; signatures and completing work are never delegated to it.
- **Decided in writing.** Every architectural choice is a numbered decision record, cited by the code that follows it.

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
