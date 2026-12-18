<p align="center">
  <img src="./assets/hero-banner.png" alt="GSPACE Orbital Receipt" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/GSPACE-drive-00a3ff?style=flat-square&labelColor=000000" alt="GSPACE" />
  <img src="https://img.shields.io/badge/layer-critical%20recurring-ffffff?style=flat-square&labelColor=000000" alt="Critical recurring layer" />
  <img src="https://img.shields.io/badge/settlement-Cardano-1c2a44?style=flat-square&labelColor=000000" alt="Cardano" />
</p>

<h1 align="center">Orbital Receipt</h1>
<p align="center"><em>Recibo de órbitas</em> · A GSPACE drive</p>

<p align="center">
  <strong>The trust layer for recurring space use: every pass, every image, every minute of link—with an owner, a clock, and a receipt.</strong>
</p>

<p align="center">
  <a href="./MEMO.md">Memo</a>
  ·
  <a href="./docs/architecture.md">Architecture</a>
  ·
  <a href="./docs/closing-rules.md">Closing rules</a>
  ·
  <a href="https://gspace.ar">gspace.ar</a>
</p>

## Overview

Orbital Receipt is the GSPACE product on the **critical recurring layer** of space use.

Operators already buy the same orbits again and again—passes, images, minutes of link. GSPACE already delivers expertise, security, audits, and forensic reading on space-dependent infrastructure. This drive extends that line into **fintech continuity**: settlement on chain, hash continuity when the ground path fails, and an incident freeze when trust is broken.

Settlement stays on Cardano. The satellite carries the hash, not the money. Banks and wallets call one API; they do not run a node.

## Thesis

| | |
| --- | --- |
| **Critical recurring layer** | Repeated space use needs a trust surface, not another constellation pitch. |
| **Owner · clock · receipt** | Who funds, who claims, when value accrues, what survives a cut. |
| **Hot path** | Cardano settles. Everyday traffic is terrestrial. |
| **Exception path** | Quorum-signed message over store-and-forward. Custody proof only. |
| **GSPACE** | Security, audits, infrastructure—critical and non-critical—now with fintech continuity. |

## Architecture

<p align="center">
  <img src="./assets/architecture.png" alt="Orbital Receipt architecture" width="100%" />
</p>

| Path | Role |
| --- | --- |
| Hot | One UTxO per agreement. The script is the clock. Stable unit for the bank. |
| Exception | Ground quorum → satellite store-and-forward → pass registry. Same hash. |
| Closing | Chain settles · Pass attests · Chain wins · Incident freezes. |

## What this repository shows

Thesis, partner memo, architecture, and closing rules.

Implementation detail is private. This repository does not claim mainnet, a market coin, or constellation operation.

## Closing rules

1. **Chain settles** — Hash in the UTxO and script acceptance move funds.  
2. **Pass attests** — Hash only in the registry proves custody; no movement yet.  
3. **Chain wins** — On disagreement, the chain is authoritative.  
4. **Incident freezes** — Quorum freezes claims; only the two parties settle.

## GSPACE

| Line | Role |
| --- | --- |
| Cyberdefense · Cybersecurity | Space-linked security posture |
| Legacy · Academia | Continuity of practice and training |
| Orbital Receipt | Fintech continuity on the same critical recurring layer |

Site: [gspace.ar](https://gspace.ar) · Instagram: [@gspacear](https://instagram.com/gspacear)

## License

Apache License 2.0. See [LICENSE](./LICENSE).

## Security

Report issues privately. See [SECURITY.md](./SECURITY.md). No secrets in this repository.
