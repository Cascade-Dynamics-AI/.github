<img src="cascade-mark.png" alt="Cascade Dynamics" width="88" align="left" style="margin-right: 16px" />

### Cascade Dynamics

**Fleet coordination from plain language, with signed evidence.**

<br clear="left" />

You describe a job in one sentence. The platform compiles it into a
structured mission, coordinates the fleet — deconfliction, reassignment
when a unit drops — and enforces safety rules at the moment a command is
issued, not just in the plan. Every run produces an Ed25519-signed
evidence bundle that someone who trusts neither of us can verify: flip
one bit and verification fails.

The core bet: **coordination is arithmetic, not a language problem.**
The deterministic coordination layer spends zero tokens per decision, so
cost doesn't grow with fleet size — and we publish the benchmarks behind
every claim, including the ones we tested and retired.

#### Start here

| | |
|---|---|
| 🐝 **[hello-swarm](https://github.com/Cascade-Dynamics-AI/hello-swarm)** | The 60-second quickstart — zero dependencies, runs against production, tamper test included |
| 🚀 **[Free beta signup](https://cascadedynamics.ai/sign-up)** | No card. Simulated fleets, mission planning, and the full evidence chain |
| 📖 **[Docs](https://cascadedynamics.ai/docs)** | API reference, authentication, webhooks |
| ⚖️ **[Claims ledger](https://cascadedynamics.ai/claims)** | Every claim mapped to its measurement — validated, partial, and retired |

#### Field notes

We're in open beta. The safety rails are bolted down and the evidence
chain is honest, but some paint is still drying — if something wobbles,
that's a bug, not a feature. Found one? Open an issue on the relevant
repo or write to [beta@cascadedynamics.ai](mailto:beta@cascadedynamics.ai).
Breaking it counts as helping.
