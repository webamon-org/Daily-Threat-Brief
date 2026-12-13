# 🛡️ Webamon Daily Threat Brief — Sunday, 13 December 2026

**TLP:CLEAR** · Estate: 156 campaigns tracked · 1,134,952 unique domains · 73.4% online

Automated campaign intelligence from Webamon. Here's what our sensors saw across tracked phishing and malware-delivery estates in the last 24 hours.

## ⭐ New campaign spotlight — Kraken darknet-market clearweb mirrors behind a sion* captcha gate

We've added a new tracked campaign this window: [Kraken + RU Darknet-Market Clearweb Mirror Network (sion* captcha gate)](https://intel.webamon.com/campaigns/d0edeae7f0993fe7e93b52d00af66bf853d54abb) — 1,695 domains, 98% online (1,558), first seen 3 August 2026, active today.

It is a clearweb gateway/mirror network for the Kraken Russian darknet marketplace and sibling markets (Slon, Mir): ~1,600 disposable advertised mirror domains across naming families kra*/krn*/krak*, slon*/alon* and mir*, spanning 15+ TLDs with .at and .cc dominant, all rendering an identical "Captcha" gate. Each gate is Cloudflare-fronted and 302/307 redirects to `https://sionN.*/?from_host=<gate>`, then to `https://<randomword>.sionN.*/` where the captcha renders before the market loads. The result is a stable two-tier many-to-few funnel into four backbone domains — sion6.at, sion7.at, sion10.to, sion11.to — with origin 185.87.121.0/24 (AS153810 MDN TECHNOLOGY LTD). Three gates were reconfirmed still hosting on 12 Dec (5krn.at, 2krn.bz, 10krak.cc → *.sion11.to).

## 📊 By the numbers (last 24h)

- **72** campaigns with activity
- **8,514** new malicious domains observed
- **665** domains went offline
- **13,781** infrastructure changes (IP/ASN/cert)
- **6,049** new page-title lures
- **200** emerging clusters live on the radar

## 🔍 What moved today

🔺 **Fastest-growing** — [Rolling sqllq.com subdomain phishing](https://intel.webamon.com/campaigns/2f41c3bbec077af4f1c44fff61a425759f949713) added 5,677 new domains — active registration/rotation in progress.

🔻 **Takedowns** — 102 domains in [Brazilian Casino Network (0007bet / 001bet / 001win / aavip)](https://intel.webamon.com/campaigns/0899610610c7f95d7b22ee8339b585b573f7a1b2) now NXDOMAIN — confirmed by double-checked DNS.

🔁 **Infra rotation** — the same Brazilian casino estate moved onto 3,574 new IPs, and [china k8 phishing portal](https://intel.webamon.com/campaigns/f8baac9d9fa365f2adf7414919aa45f6f37a0450) onto 3,726 new IPs — refresh blocklists.

🎭 **Lure refresh** — [Brazilian Online Casino Doorway Network (Cassino Online Brasil, 944bet / 001WIN / 0007bet)](https://intel.webamon.com/campaigns/b78ce38e9f9e53ef933db4c098dc27ef239353a6) deployed 1,187 new page titles — templates are being rotated.

## 🎯 Campaigns worth a look

**[Fake CAPTCHA Gate Network (Verifying you are human)](https://intel.webamon.com/campaigns/aa0b592f46ffd72770beb082f8234379602ced70)** — 55,171 domains at 99% online, with 331 new domains today.

**[Femo IT (AS214351) Bulletproof Phishing Estate + verificator.cc ClickFix](https://intel.webamon.com/campaigns/da5add1b8957951473127d5061d2eed4e89f68bd)** — 40 new domains and 22 fresh lures including VALORANT and Verification skins.

## 📡 On the radar — emerging clusters

 200 clusters are live. Sharpest 24h growth:

    scripts cluster — 9,958 domains, +738 (08014vb0[.]cn)
    dom cluster — 9,908 domains, +738 (001221n[.]cn)
    dom_structure cluster — 9,857 domains, +738 (001221n[.]cn)
    cookie_names cluster — 9,956 domains, +143 (My Store)
    cert_san cluster — 9,973 domains, +88 (Facebook)

See the full brief and every tracked campaign live in the Webamon console → intel.webamon.com/campaigns

Full Pdf Brief is available daily from 12:00UTC on our DTB Github Repo → https://github.com/webamon-org/Daily-Threat-Brief

---

*Generated from Webamon campaign intelligence · TLP:CLEAR · Full daily brief and live feeds at [intel.webamon.com](https://intel.webamon.com)*
