# Threat Research Notes

Public notes on malware families I investigate. First entry: **GhostBroker**, an Android threat active since late October 2026.

---

## GhostBroker — Android dropper turning "investment apps" into rooted RATs (AuroraEx campaign)

**TL;DR** — `GhostBroker` is an Android trojan distributed through **AuroraEx**, a fraudulent crypto/forex investment platform used in pig-butchering-style scams. The APK poses as the platform's trading app (`com.auroraex.app`, shown as "AURORAEX") while silently exploiting kernel LPEs to gain temporary root, enabling **live screen streaming (via scrcpy), full remote control (via a modified vitRemote), and device takeover**. Primary research by **ESET** (December 2026); this note documents my verification of the sample's public intelligence across VirusTotal, Hybrid Analysis and Koodous, and consolidates public IoCs.

### 1. Campaign overview

| Item | Detail |
|---|---|
| Delivery | `https://auroraex[.]info/media/android.apk` pushed to scam victims (invitation-only platform, USDT/TRC-20 deposits); domain registered 2025-04-03, platform active since ~May 2025 |
| Android wave | APK signing cert created 2026-10-20; first public submission 2026-10-30 |
| Exploits | **CVE-2026-43499 ("GhostLock")** — first documented in-the-wild Android use; **CVE-2026-43284 ("Dirty Frag")** via the public DFRoot tool. Both fixed in the 2026-11-05 Android security patch level |
| Exploit arsenal | `backends.json` bundles **133 exploit profiles** fingerprinting device model/codename/kernel for Samsung (Galaxy S25, Z Fold7), Google Pixel 10, Xiaomi 17T Pro, Redmi, OPPO, OnePlus, vivo iQOO Neo13 |
| Root persistence | Root is **temporary** (lost on reboot); re-exploited by `BootReceiver` and a 15-minute `AlarmManager` job |
| C2 | WebSocket `wss://relay.168[.]bot` (hard-coded); admin panel at `admin.168[.]bot` |
| iOS counterpart | **DarkSwordBroker**, disguised as VPN app "AuraTunnel" (`ios.ipa`) — steals Keychain, Apple Notes and 150+ crypto-wallet app containers, using a public DarkSword exploit chain (CVE-2025-43520) and a bad_query sandbox escape |

### 2. Android sample identity (verified on VirusTotal / Hybrid Analysis / Koodous)

| Field | Value |
|---|---|
| File name | `android.apk` |
| Size | 19.13 MB (20,057,242 bytes) |
| SHA-256 | `a20808c5b9e399332eea33c8037182c2811b93a850791e970d8826658d21916a` |
| SHA-1 | `73ae318221cc6b5bb3c872c700f173cf4c6d1bf9` |
| MD5 | `efbe718703dd91da896b4e8e2bbf94d5` |
| Package | `com.auroraex.app` (version 1.0.3 / internal 1003, minSdk 24, targetSdk 34) |
| Certificate | self-signed, CN/O = `AURORAEX`, C = US, OU = App; valid from 2026-10-20; serial `b0ca1975c8d39eaa`; SHA-1 thumbprint `093237733a6c70b27d1e093de27546d70f6970cb` |
| Contents | 1,594 files (37.86 MB uncompressed): **64 ELF `.so`, 75 `.bin`, 2 DEX, 1 JSON (exploit config), 1 script** — "Contains one or more Linux executables" |

### 3. Component map (from the manifest)

- Thin client: `com.auroraex.app.MainActivity` (WebView shell of the trading platform)
- Remote-control bundle: `com.vvtool.vitremote.*`
  - Activities: `MainActivity`, `OnboardingActivity`, `ProjectionActivity`
  - Services: `CaptureService`, `RemoteService`, `WakeService`
  - Receivers: `AdminReceiver` (device admin), `BootReceiver`, `KeepAliveReceiver`, `WakeReceiver`
  - Accessibility service declared (`android.accessibilityservice.AccessibilityService`)
- Behavior per ESET: root script `prov.sh` grants accessibility + screen capture (PROJECT_MEDIA), device admin and battery-optimization exemptions; `sup_scrcpy.sh` keeps the scrcpy-based mirroring alive on a 5-second loop; MediaProjection fallback if rooting fails
- Attacker-side remote control reuses the open-source **vitRemote** project (taps, swipes, text entry, volume, screenshots) — technique overlap with TZRat's scrcpy abuse

### 4. Indicators of compromise (public, from ESET's repository)

**Hashes**

```
a20808c5b9e399332eea33c8037182c2811b93a850791e970d8826658d21916a  android.apk (GhostBroker)
b6da1611b0c069e449b3f497ea55b59e7a9f3271ff2b208485d8f1f86f46c9c4  ios.ipa     (DarkSwordBroker)
```

**Network**

```
auroraex.info        h5.auroraex.net      (distribution, Cloudflare-fronted — offline since the report)
relay.168.bot        admin.168.bot        a.168.bot       (C2 / admin)
82.21.80.108         (C2 hosting, GLOBAL COMMUNICATION NETWORK LIMITED)
```

**Detection names**

```
Android/Spy.GhostBroker.A                              (ESET)
Android/Exploit.CVE-2026-43499.{I,A,E,F}               (ESET)
Android/Exploit.CVE-2026-43284.D                       (ESET)
iOS/DarkSwordBroker.A                                  (ESET)
Android.Backdoor.GhostBroker.1.origin                  (Dr.Web)
trojan.expl/cve202643499                               (popular VT label, 33/65)
Exploit.CVE-2026-43499                                 (Ikarus)
```

### 5. Defensive recommendations

1. Patch to the **2026-11-05 (or later) Android security patch level** — both LPEs are fixed there
2. Treat **sideloaded APKs from investment/romance-scam flows** as hostile: block unknown-sources installs via MDM, alert on `AccessibilityService` + `DEVICE_ADMIN_ENABLED` + `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` combinations
3. Hunt for: `scrcpy` server processes outside managed tooling, `boot_received`-triggered exploit loops, WebSocket C2 to `*.168.bot`, ELF binaries dropped from APK assets
4. Block the domains/IPs above; note the campaign rotates infrastructure, so pivot on the 133-profile `backends.json` fingerprints rather than only static indicators

### 6. References

- ESET WeLiveSecurity: *Trading trouble: GhostBroker roots Android devices while DarkSwordBroker targets iOS* (December 2026)
- ESET malware-ioc repository: `github.com/eset/malware-ioc` → `darkswordbroker_ghostbroker`
- BleepingComputer: *New GhostBroker Android malware uses 133 exploits to root devices*
- The Record: *Scammers deploy new Android and iOS malware*
- Public sample intelligence: VirusTotal, Hybrid Analysis, Koodous (all three host the Android build; Koodous gates downloads to paid tiers)

## Notes

- [DarkSwordBroker — iOS companion of the AuroraEx campaign](notes/darkswordbroker-ios.md)
- [AuroraEx / GhostBroker — public sample availability verification log](notes/auroraex-verification-log.md)

---

*Author: liuyihui1998 — threat intelligence researcher. This note synthesizes ESET's public research with my own cross-platform verification of public telemetry; no sandbox detonation was performed in preparing it. Contact: via GitHub issues.*
