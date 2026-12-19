# DarkSwordBroker — iOS companion of the AuroraEx campaign

Companion note to the [GhostBroker Android analysis](../README.md). Same campaign, iOS side: **DarkSwordBroker**, distributed as the free VPN app **"AuraTunnel"**. Primary research by **ESET** (December 2026); this note consolidates the public technical picture and adds cross-platform verification status.

## Distribution

- Unsigned IPA served at `https://auroraex[.]info/media/ios.ipa` (`ios.ipa`, SHA-1 `59e5a9a65f5d4051fd2ff4b8c54df638a2dd967c`)
- Sideloading only — the scam page suggests tools such as Sideloadly / TrollStore
- First public submission 2026-10-30; SHA-256 in ESET's IoC repository: `b6da1611b0c069e449b3f497ea55b59e7a9f3271ff2b208485d8f1f86f46c9c4`

## Execution paths (per ESET)

The IPA embeds three paths and picks one at runtime:

1. **Kernel exploit — CVE-2025-43520** (use-after-free), taken from the public **DarkSword** exploit chain (documented March 2026). Targets iPhone 12–16 Pro Max and M1–M4 iPads on iOS 17.0–18.7.1 and 26.0–26.0.1. Injects code into `SpringBoard`, `configd` and `securityd` via thread-exception hijacking; the code references `opa334` (the Dopamine jailbreak author's handle).
2. **Sandbox escape — "bad_query"** PoC by researcher *forcequitOS*: impersonates Apple's `MobileHouseArrest` service and abuses `containermanagerd` with a path traversal. Used on A19/M5 devices (where kernel exploitation is presumably blocked by Memory Integrity Enforcement) and iOS 26.0.2–26.6.1 / 27 beta.
3. **Abort** cleanly on unsupported configurations.

## What it steals

- **Keychain**: `keychain-2.db` + WAL logs + `device.kb`; decrypted on-device by a modified **P7 DarkSword** keychain-decryption component (documented October 2026) that abuses `AppleKeyStore` via `securityd`; output file `keychain_c2_dump.json`
- **Crypto wallets**: containers of **150+ wallet apps** (Trust Wallet, MetaMask, Coinbase Wallet, Phantom, Rabby, Cake Wallet, imToken, …)
- **Apple Notes** containers
- Exfiltration: compressed archives to the C2 `admin.168[.]bot`
- VPN tunnel: `82.21.81[.]164:13300` (AS152179, Singapore hoster) — the "AuraTunnel" VPN functionally works, which is what keeps victims from suspecting anything

## Why this matters for Android analysts

The two brokers share infrastructure (`admin.168[.]bot`, `relay.168[.]bot`, hosting at `82.21.80[.]108`) and a shared operational pattern: a *functional-looking app* (trading platform / free VPN) whose real payload is memory-corruption exploitation, credential-store theft and wallet draining. Tracking either family should pivot on the shared 168[.]bot infrastructure rather than single indicators.

## References

- ESET WeLiveSecurity: *Trading trouble: GhostBroker roots Android devices while DarkSwordBroker targets iOS* (December 2026)
- ESET malware-ioc: `github.com/eset/malware-ioc` → `darkswordbroker_ghostbroker`
- Public DarkSword exploit-chain write-ups (March 2026) and P7 DarkSword keychain-decryption component (October 2026)

*Author: liuyihui1998 — synthesis of public research; no dynamic detonation performed.*
