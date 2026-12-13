# Souhi

**Souhi** builds managed anti-cheat and protocol security infrastructure for **Minecraft Bedrock** networks.

Hosted upstream on **WaterdogPE** in France, our proxy layer filters malformed traffic before decoding, hardens the native Bedrock protocol, and catches gameplay cheats without consuming backend game-server TPS.

## What We Build

- **Upstream Protocol Guard:** Pre-decode frame cutoffs (> 4 MiB), skin and sub-chunk flood rate limiting, 3D skin normalization, and 21 packet validators.
- **Latency-Aware Detection Engine:** Physics replay, 40-tick combat rewind, and client-acknowledged world, effect, and teleport checks designed to prevent false positives on high-latency connections.
- **Asset & World Protection:** Proxy-side Anti-Xray, decoy entity indirection, and anti-duplication inventory verification.
- **Backend Transport Bridge:** Seamless pairing between our WaterdogPE runtime and downstream servers via `Transport-WD`.

## Supported Server Software

- Axolotl-PM
- PowerNukkitX
- DragonFly
- Nukkit / Nukkit-MOT
- Lumi

## Links

- **Website & Dashboard:** [souhi.ac](https://souhi.ac)