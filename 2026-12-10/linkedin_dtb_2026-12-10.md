# 🛡️ Webamon Daily Threat Brief — Thursday, 10 December 2026

**TLP:CLEAR** · Estate: 155 campaigns tracked · 1,125,703 unique domains · 73.3% online

Automated campaign intelligence from Webamon. Here's what our sensors saw across tracked phishing and malware-delivery estates in the last 24 hours.

## ⭐ New campaign spotlight — Chinese hookup-quiz funnel to off-store APK

We've added a new tracked campaign this window: [Chinese Hookup-Quiz APK Funnel (现在约晚上见 / .vip)](https://intel.webamon.com/campaigns/73a5548a0baf940b929901f690452d4d76c82148) — 12,167 domains, 34% online (4,144), first seen 20 August 2026, active today.

A Chinese-language hookup lure sits on throwaway random .vip/.com/.cc domains (6 letters + 3-4 digits, Dynadot, registered 1-2 days before first scan), rotating roughly 100 new domains a day. An 11-step consent quiz — privacy promise, hookup-only pickers, fake "216 women near you, 87 online" — ends at an app button that OS-detects: Android receives an off-store APK (kokcsgo[.]com in Oct, *.eyrhix[.]cn in Dec), iOS a shortlink (nzctjvr[.]com, jiuyangjx[.]com). Every page load POSTs install telemetry to an AWS Hong Kong IP (43.213.75.63, 43.213.30.217). The shared kit (dom_structure b62baa9d) covers 12,134 domains across 12,829 scans; the APK has not yet been detonated. It is a sibling of — with no overlap to — the [Chinese Fake-Hookup Adult Scam (.vip)](https://intel.webamon.com/campaigns/d03d108c5d06cdd9a37ac976e3de3b4adbcc2ee6) fleet.

## 📊 By the numbers (last 24h)

- **58** campaigns with activity
- **2,234** new malicious domains observed
- **1,101** domains went offline
- **2,180** infrastructure changes (IP / ASN / cert)
- **1,883** new page-title lures
- **200** emerging clusters live on the radar

## 🔍 What moved today

🔺 **Fastest-growing** — [Rolling sqllq.com subdomain phishing](https://intel.webamon.com/campaigns/2f41c3bbec077af4f1c44fff61a425759f949713) added 1,773 new domains — active registration/rotation in progress.

🔻 **Takedowns** — 329 domains in the [Chinese Gambling Portal Cluster (Dafa 6622 / Sun City / Vegas)](https://intel.webamon.com/campaigns/0186ddfd8038cf5a3cdb0d0619417f71b1874352) now resolve NXDOMAIN — confirmed by double-checked DNS.

🔁 **Infra rotation** — [Brazilian Casino Network (0007bet / 001bet / 001win / aavip)](https://intel.webamon.com/campaigns/0899610610c7f95d7b22ee8339b585b573f7a1b2) moved onto 999 new IPs, and [Brazilian 'Plataforma Oficial' Betting Kit Family](https://intel.webamon.com/campaigns/f04cc4c7e2513dcd0015e26eea0755ea908f3aab) onto 294 — refresh blocklists.

🎭 **Lure refresh** — the same Brazilian Casino Network deployed 864 new page titles; content templates are being rotated.

## 🎯 Campaigns worth a look

**[Fake CAPTCHA Gate Network (Verifying you are human)](https://intel.webamon.com/campaigns/aa0b592f46ffd72770beb082f8234379602ced70)** — 53,045 domains at 99% online, with 362 new domains and 16 infra changes this window.

**[china k8 phishing portal](https://intel.webamon.com/campaigns/f8baac9d9fa365f2adf7414919aa45f6f37a0450)** — 57,685 domains, 370 infrastructure changes and 97 domains offline in 24h.

## 📡 On the radar — emerging clusters

 200 emerging clusters are live — unattributed infrastructure large enough to promote to tracked campaigns. Sharpest 24h growth:

    ns_set cluster — 9,735 domains, +40 in a day (Sign in · Cloudflare Access)
    ns_set cluster — 9,719 domains, +25 (127631[.]xyz)
    tech cluster — 9,940 domains, +22 (4444.com by SHEMIM)


See the full brief and every tracked campaign live in the Webamon console → intel.webamon.com/campaigns 

Full Pdf Brief is available daily from 12:00UTC on our DTB Github Repo → https://github.com/webamon-org/Daily-Threat-Brief 

---

*Generated from Webamon campaign intelligence · TLP:CLEAR · Full daily brief and live feeds at [intel.webamon.com](https://intel.webamon.com)*
