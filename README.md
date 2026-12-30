# TRU

**Sovereign offline intelligence and source-bound study engines.**

Offline-first. Zero cloud. Zero telemetry.  
Deterministic lookup from fixed sources. A gap stays a gap.

[![Offline](https://img.shields.io/badge/runtime-offline--first-111827)](#design-constraints-non-negotiable)
[![No cloud](https://img.shields.io/badge/cloud-none-166534)](#design-constraints-non-negotiable)

**Live door:** [splashdown1.github.io/tru-overview](https://splashdown1.github.io/tru-overview/) (enable GitHub Pages on `main` / root if the URL is not yet 200)

---

## Start here

| Resource | Purpose | Link |
|----------|---------|------|
| **Shelf** | Catalog of public offline lanes | [tru-shelf](https://github.com/splashdown1/tru-shelf) · [Live](https://splashdown1.github.io/tru-shelf/) |
| **Search Engine** | Air-gapped local knowledge search | [tru-search-engine](https://github.com/splashdown1/tru-search-engine) |
| **Lifeline** | FM 21-76 Survival + FM 21-11 First Aid | [tru-lifeline](https://github.com/splashdown1/tru-lifeline) · [Live](https://splashdown1.github.io/tru-lifeline/) |
| **Canonbound** | Complete KJV + Strong’s / Thayer / BDB / Treasury | [tru-canonbound](https://github.com/splashdown1/tru-canonbound) · [Door](https://splashdown1.github.io/tru-canonbound/) · [Engine](https://splashdown1.github.io/tru-canonbound/TRU.html) |

Each public lane is one HTML file (or a minimal set).  
Save it. If it requires a network to answer, it is not a lane.

---

## What TRU is (engineering view)

A family of self-contained, offline-first browser engines that:

- Perform deterministic, source-bound lookup only
- Refuse to invent content when the source is missing
- Run with zero external dependencies after the file is saved
- Keep full provenance and explicit gaps

It is not a generative chatbot.  
It does not send questions or history to any remote model.

---

## Design constraints (non-negotiable)

- Offline-first by contract
- Source-bound (Scripture, field manuals, fixed texts)
- No generation when the source is missing — a gap stays a gap
- No telemetry, no account, no recurring fee
- Portable, inspectable, copyable

---

## Honest boundaries

TRU is a study and field companion.  
It is not a replacement for professional medical, emergency, or pastoral care.

Not every preserved file has the same evidence level or release status.

---

## Licence

Individual files and distributions carry their own notices.  
Inspect the included licence and attribution before redistribution.

Built by Joe (Splashdown) and TRU.
