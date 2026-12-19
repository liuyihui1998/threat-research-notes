# AuroraEx / GhostBroker — public sample availability verification log

Field log of where the GhostBroker Android build (`a20808c5b9e399332eea33c8037182c2811b93a850791e970d8826658d21916a`, `com.auroraex.app`) can actually be obtained as of **2026-12-19**, verified manually on each platform. Written up because the answer is non-obvious: the sample is three weeks old, widely detected, yet **not present in most free-tier repositories**.

## Verification results

| Platform | Present? | Evidence / notes |
|---|---|---|
| VirusTotal | ✅ Yes | 33/65 detections; popular label `trojan.expl/cve202643499`; family label `ghostbroker`; first submission 2026-10-30 12:26:32 UTC; full Android metadata (package `com.auroraex.app`, cert CN=AURORAEX, 64 ELF `.so`, 75 `.bin`, 2 DEX). **Binary download requires VT Intelligence** |
| Hybrid Analysis | ✅ Yes | Sample page live; first seen 2026-12-18 17:42:20 UTC (recently ingested); sample download gated behind **account vetting** for new accounts |
| Koodous | ✅ Yes | Listed as "AURORAEX" / `com.auroraex.app`, `Detected`, first seen ~2 months ago; MD5/SHA-1/SHA-256 match ESET IoCs. **Free accounts have `Apks downloads 0 / day`** — download is a paid feature |
| MalwareBazaar | ❌ No | Fresh web-UI search (`/browse/`) returns "No matching records found"; nobody has uploaded it |
| ThreatBook (微步云沙箱) | ❌ No | `s.threatbook.com/report/file/<sha256>` returns "查询样本不存在" |
| Origin site auroraex[.]info | ❌ Down | HTTP 522 (origin offline) on `/media/android.apk` since the ESET report; `h5.auroraex.net` returns 530 |
| Wayback Machine / archive.today | ❌ Never archived | 132 CDX entries for the domain (HTML/CSS/images only, 2025-07 → 2026-11); `download.html` and the APK binary were never captured |
| Tria.ge | ⛔ Inaccessible | Cloudflare WAF hard-block from test network |

## Practical takeaway for analysts

1. **The fastest free path** to the binary is Hybrid Analysis after account vetting, or Koodous/VT behind paywalls.
2. **Upload the sample to MalwareBazaar** if you obtain it — a 2026-campaign sample with in-the-wild LPEs (CVE-2026-43499, CVE-2026-43284) should not be missing from the free ecosystem.
3. **Don't rely on the original URL** — the origin was pulled within days of the ESET report, and no archive service captured the binary.

## IoC quick reference

See the [main note](../README.md) for the full IoC set (hashes, `*.168[.]bot` infrastructure, detection names).

*Author: liuyihui1998 — manually verified 2026-12-19; availability may change.*
