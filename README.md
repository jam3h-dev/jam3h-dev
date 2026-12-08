### AI-Native Software, Edge Systems & QA/Eval Builder · [cv.jam3h.dev](https://cv.jam3h.dev)

Building and shipping production web apps, Cloudflare Workers/Durable Objects edge systems, and guardrailed AI agents from Muscat, Oman (`UTC+4`). Open to remote engineering roles worldwide (`2,060+` GitHub contributions in the last year · `345+` deployments).

- **Interactive Portfolio & JD Fit Matcher:** [cv.jam3h.dev](https://cv.jam3h.dev) (30-case Playwright audit, 0 P0s)
- **3-Min Technical Walkthrough:** [Loom Video](https://www.loom.com/share/b1b12b75a9eb4056884e6c4505db3737)
- **Contact:** `alsaaidiabdulrahman@gmail.com` · [LinkedIn](https://www.linkedin.com/in/abdulrahman-alsaaidi-584996414/)

#### Selected Shipped Systems & Open Source
- **[VoltCage QNX](https://github.com/jam3h-dev/voltcage-qnx)** ([2:56 Demo](https://youtu.be/VUNrKST5hB4) · [Dev.to Codelab](https://dev.to/abdulrahman_alsaaidi/build-a-microkernel-isolated-350-kw-ev-fast-charger-safety-controller-on-qnx-80-25hf)) — Microkernel-isolated 350 kW EVSE safety controller in C on QNX 8.0 (QEMU, simulated ADC) isolating an untrusted AI advisor behind 5 ms IPC timeouts, `procmgr_ability` lockdown, and SHA-256 audit chains; cut fault-workload misses from `29/202` to `0/231` and GFCI trip latency from `188.4 ms` to `76.5 us` (`95/95` pytest, `18/18` live QNX checks).
- **[CursedForge](https://cursedforge.jam3h.dev)** ([Repo](https://github.com/jam3h-dev/cursedforge)) — Deterministic edge multiplayer game studio on Cloudflare Workers, SQLite Durable Objects & React Flow. `fast-check` property-based tests caught a real `mulberry32` PRNG determinism bug before launch (`95/95` Vitest tests).
- **[SafeTriage](https://github.com/jam3h-dev/safetriage)** ([Dev.to Post-Mortem](https://dev.to/abdulrahman_alsaaidi/the-bugs-inside-my-own-guardrails-what-almost-broke-safetriage-at-agentware-2026-57ia)) — Autonomous Python triage agent parsing untrusted MIME/HTML/.ics inputs, governed by a deterministic PolicyEngine with SHA-256 execution traces and adversarial trap-pack testing.
- **[JAM3H](https://jam3h.dev)** — Live Arabic real-time multiplayer party-game platform (5 live games, Redis state sync, OMR Tap Payments) + hardened bilingual AI concierge (`10/10` live red-team probes passed).
- **[LendLoop](https://github.com/jam3h-dev/lendloop)** — Full-stack tool-lending & self-hosted Docker n8n workflow app with RBAC and constant-time HMAC-SHA256 webhook verification (`46/46` Vitest tests).
- **Production SMB AI Concierge** ([Live Agent](https://j9rn0sgt4hlm.run.agentplace.io)) — Deterministic 2026-2028 pricing math, CSV guest-cap validation (`6/6` upload edge cases), and pre-filled tour intake.
- **Hisn Al-Dhakireen** — 8-language offline-first Android app (TypeScript, React, Capacitor, IndexedDB, Firestore, Kotlin).

#### Core Stack
`C` · `TypeScript` · `Python` · `SQL` · `React / Next.js` · `Node.js` · `Cloudflare Workers & Durable Objects` · `QNX 8.0 RTOS (QEMU)` · `Docker` · `n8n` · `Playwright` · `Vitest` · `fast-check (PBT)` · `Claude Code` · `Kiro IDE` · `MCP`
