# 🛡️ Webamon Daily Threat Brief — Saturday, 19 December 2026

**TLP:CLEAR** · Estate: 159 campaigns tracked · 1,146,293 unique domains · 71.4% online

Automated campaign intelligence from Webamon. Here's what our sensors saw across tracked phishing and malware-delivery estates in the last 24 hours.

## ⭐ New campaign spotlight — Microsoft 365 sign-in clone with MFA capture

We've added a new tracked campaign this window: [Microsoft 365 Sign-In Clone with MFA Capture (rotating-title kit)](https://intel.webamon.com/campaigns/9f07a5733a6b4abcad1e9c989e9f927358266ce5) — 16 domains, 56% online (9), first seen 18 August 2026, active today.

The kit clones Microsoft 365 / Entra sign-in, collects email and password, then walks the victim through "Stay signed in?", SMS code and Authenticator number-match screens (MFA capture; real-time relay is inferred from the screens, not observed). The form posts to a relative `validate` endpoint, supports 13 UI languages, and letter-spaces its on-page text. Critically, the page title is a generic rotating phrase — "Verify your account", "Security verification required" — that never names Microsoft, so title and tag searches miss it. Five page builds since 18 Aug 2026 (the newest sets `window.__onyx_o365`); domains sit on retail registrars and burn fast — the 18 Dec seed lost DNS within four hours. Content marker for new builds: `dom:verify_sms.png`.

## 📊 By the numbers (last 24h)

- **77** campaigns with activity
- **5,205** new malicious domains observed
- **19,531** domains went offline
- **15,237** infrastructure changes (IP / ASN / cert)
- **6,099** new page-title lures
- **200** emerging clusters live on the radar

## 🔍 What moved today

🔺 **Fastest-growing** — [Rolling sqllq.com subdomain phishing](https://intel.webamon.com/campaigns/2f41c3bbec077af4f1c44fff61a425759f949713) added 3,097 new domains — active registration/rotation in progress.

🔻 **Takedowns** — 17,545 domains in the [Chinese Gambling Portal Cluster (Dafa 6622 / Sun City / Vegas)](https://intel.webamon.com/campaigns/0186ddfd8038cf5a3cdb0d0619417f71b1874352) are now NXDOMAIN — confirmed by double-checked DNS.

🔁 **Infra rotation** — [Brazilian Casino Network (0007bet / 001bet / 001win / aavip)](https://intel.webamon.com/campaigns/0899610610c7f95d7b22ee8339b585b573f7a1b2) moved onto 4,124 new IPs; the Dafa 6622 cluster shifted onto 105 new IPs — refresh blocklists.

🎭 **Lure refresh** — [Brazilian Online Casino Doorway Network (Cassino Online Brasil, 944bet / 001WIN / 0007bet)](https://intel.webamon.com/campaigns/b78ce38e9f9e53ef933db4c098dc27ef239353a6) deployed 1,191 new page titles — templates are being cycled.

## 🎯 Campaigns worth a look

**[Fake CAPTCHA Gate Network (Verifying you are human)](https://intel.webamon.com/campaigns/aa0b592f46ffd72770beb082f8234379602ced70)** — 479 new domains on a 58,215-domain estate that is 99% online.

**[Femo IT (AS214351) Bulletproof Phishing Estate + verificator.cc ClickFix](https://intel.webamon.com/campaigns/da5add1b8957951473127d5061d2eed4e89f68bd)** — 30 new domains and 10 new lures across 3,923 tracked domains.

## 📡 On the radar — emerging clusters

 200 clusters are live. Sharpest 24h growth:

    header_order cluster — 9,943 domains, +235 (062iptv[.]com)
    dom_structure cluster — 9,892 domains, +178 (Loading...)
    scripts cluster — 9,936 domains, +71 (017brl-ios[.]com)
    cookie_names cluster — 9,916 domains, +64 (Agino AI LLC)
    ns_set cluster — 9,958 domains, +40 (2week[.]de)


See the full brief and every tracked campaign live in the Webamon console → intel.webamon.com/campaigns

Full Pdf Brief is available daily from 12:00UTC on our DTB Github Repo → https://github.com/webamon-org/Daily-Threat-Brief

---

*Generated from Webamon campaign intelligence · TLP:CLEAR · Full daily brief and live feeds at [intel.webamon.com](https://intel.webamon.com)*
