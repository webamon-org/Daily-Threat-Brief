# 🛡️ Webamon Daily Threat Brief — Tuesday, 22 December 2026

**TLP:CLEAR** · Estate: 161 campaigns tracked · 1,152,959 unique domains · 71.1% online

Automated campaign intelligence from Webamon. Here's what our sensors saw across tracked phishing and malware-delivery estates in the last 24 hours.

## ⭐ New campaign spotlight — "Official Site" supplement store factory

We've added a new tracked campaign this window: [Fake 'Official Site' Supplement Store Factory (typosquat affiliate stores)](https://intel.webamon.com/campaigns/28845c6f12ecd85b0c2e8261ea90dfdc7aa4e610) — 999 domains, 89% online (894), first seen 10 October 2026, active today.

One operator registers 10 to 27 typo and suffix variants of each supplement product name (doubled letters, -us, -web, -store, -buy, -official, and a misspelt -shoap suffix on 44 domains), all at Wix.com Ltd and minutes apart, then serves a static store whose title claims to be the product's "Official Site" (79/69/49 dollar packs, Made in USA / FDA Registered / GMP Certified badges, 60 day guarantee). Every Order button points to /order/, a 302 into an affiliate link: on rescan, avenapeakus[.]com and revirril[.]com both route via maxweboffers[.]com (offer 13397) into a BuyGoods checkout for a *different* product. The 21 Dec census found 986 title-matched stores across 186 product names, with 28 registered in a single 33-minute window; 263 further domains sit staged as cPanel default pages. Checkout was never followed — redirect targets are observed only.

## 📊 By the numbers (last 24h)

- **69** campaigns with activity
- **1** new campaign tracked
- **4,267** new malicious domains observed
- **1,713** domains went offline
- **12,604** infrastructure changes (IP/ASN/cert)
- **5,945** new page-title lures
- **200** emerging clusters live

## 🔍 What moved today

🔺 **Fastest-growing** — [Rolling sqllq.com subdomain phishing](https://intel.webamon.com/campaigns/2f41c3bbec077af4f1c44fff61a425759f949713) added 2,757 new domains — active registration/rotation in progress.

🔻 **Takedowns** — 980 domains in [Brazilian Casino Network (0007bet / 001bet / 001win / aavip)](https://intel.webamon.com/campaigns/0899610610c7f95d7b22ee8339b585b573f7a1b2) are now NXDOMAIN, confirmed by double-checked DNS.

🔁 **Infra rotation** — the same Brazilian casino estate moved onto 4,107 new IPs, while [Brazilian 'Plataforma Oficial' Betting Kit Family](https://intel.webamon.com/campaigns/f04cc4c7e2513dcd0015e26eea0755ea908f3aab) shifted onto 3,545 new IPs — refresh blocklists.

🎭 **Lure refresh** — [Brazilian Online Casino Doorway Network (Cassino Online Brasil, 944bet / 001WIN / 0007bet)](https://intel.webamon.com/campaigns/b78ce38e9f9e53ef933db4c098dc27ef239353a6) deployed 1,193 new page titles.

## 🎯 Campaigns worth a look

**[Fake CAPTCHA Gate Network (Verifying you are human)](https://intel.webamon.com/campaigns/aa0b592f46ffd72770beb082f8234379602ced70)** — 264 new domains this window across a 59,148-domain estate at 99% online, tagged as newly registered yesterday.

**[china k8 phishing portal](https://intel.webamon.com/campaigns/f8baac9d9fa365f2adf7414919aa45f6f37a0450)** — 2,274 infrastructure changes against 58,033 domains; heavy re-hosting with only 29 new domains.

## 📡 On the radar — emerging clusters

 200 clusters are live. Sharpest 24h growth:

    ns_set cluster — 9,768 domains, +108 (005bet | Experimente uma vasta gama de jogos)
    ns_set cluster — 9,973 domains, +71 (11KK.com-platform Oficial Slots Brasil)
    ns_set cluster — 9,991 domains, +21 (2week[.]de)
    cert_san cluster — 9,892 domains, +16 (2bseenstudio[.]com)

See the full brief and every tracked campaign live in the Webamon console → intel.webamon.com/campaigns

Full Pdf Brief is available daily from 12:00UTC on our DTB Github Repo → https://github.com/webamon-org/Daily-Threat-Brief

---

*Generated from Webamon campaign intelligence · TLP:CLEAR · Full daily brief and live feeds at [intel.webamon.com](https://intel.webamon.com)*
