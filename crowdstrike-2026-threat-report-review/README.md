# CrowdStrike 2026 Global Threat Report: summary and reflection

**Type:** threat landscape review · **Date:** November 2026 · **Author:** BlackWolfy
**Source:** [CrowdStrike 2026 Global Threat Report](https://www.crowdstrike.com/explore/2026-global-threat-report)

> A summary of the main trends in CrowdStrike's yearly threat report, and what they mean for individuals and for organisations.

## Summary

**AI-accelerated attacks.** Attacks by AI-enabled adversaries grew by 89% in 2025 compared with 2024. Attackers used AI to write more convincing phishing, translate lures, create fake personas (for example North Korea's FAMOUS CHOLLIMA getting hired as remote IT workers) and generate scripts and malware. AI systems themselves became part of the attack surface: attackers exploited AI platforms, published fake AI tools and experimented with prompt injection and jailbreaks. The report notes that AI mostly makes existing techniques faster rather than inventing new ones.

**The evasive adversary.** CrowdStrike calls 2025 "the year of the evasive adversary". Instead of obvious malware, attackers abused what organisations already trust: valid credentials, legitimate admin tools, approved SaaS integrations and suppliers. **82% of detections were malware-free** (51% in 2020), and fake CAPTCHA pages that trick users into running commands grew by 563%. Average **breakout time fell to 29 minutes**, and the fastest case took 27 seconds. In one case CHATTY SPIDER used voice phishing to get remote access at a law firm and tried to steal data within four minutes.

**Ransomware and cross-domain attacks.** Big-game-hunting ransomware remains the main criminal threat. Groups such as SCATTERED SPIDER, BLOCKADE SPIDER and PUNK SPIDER (198 intrusions, up 134%) avoid well-protected endpoints and move through blind spots: help desks, cloud identities, SaaS, virtual servers and unmanaged devices.

**State actors, cloud and supply chains.** China-linked activity rose by 38% (logistics by 85%), focusing on VPNs, firewalls and other edge devices; WARP PANDA stayed hidden in one network for 22 months. Russia's COZY BEAR impersonated trusted contacts and sent victims to real Microsoft login pages. Cloud intrusions grew by 37% (266% for state actors), valid-account abuse caused 35% of cloud incidents, and zero-day exploitation before disclosure grew by 42%. North Korea's PRESSURE CHOLLIMA stole USD 1.46 billion in cryptocurrency through trojanized software, and hundreds of npm packages were infected with the Shai-Hulud stealer.

**Recommendations.** Secure the organisation's own use of AI; treat identity and SaaS as main attack surfaces (phishing-resistant MFA, least privilege); connect monitoring across endpoints, cloud and identity; secure the software supply chain; patch edge devices quickly; hunt proactively; train people to recognise phishing and phone scams.

## Personal perspective

The report made me more aware of how much AI has sped up attacks. Sometimes it feels that people cannot learn fast enough to keep pace, and it shows how much I still have to learn to protect myself and to help companies, family and friends.

All these trends affect me directly or indirectly, because we are all connected. In October 2026 a power failure in a Google Cloud data centre disrupted many cloud services for about six hours, and several services I use were unavailable. That showed me that physical infrastructure is part of security too. What surprised me most was how many groups exist: CrowdStrike tracks 281 of them. I used to think these groups planned attacks for years, but the report shows how fast they have become: new vulnerabilities are sometimes exploited within days, and once inside, attackers need on average only 29 minutes to spread.

## Organisational perspective

The numbers should make every company ask: "Are we really safe?" Organisations should look for their own weaknesses through penetration tests, red team exercises and bug bounty programs, and do proper risk management, starting with the areas the report highlights: identities (phishing-resistant MFA and strict identity checks at the help desk), internet-facing devices such as VPNs and firewalls (patched within days), and suppliers and SaaS integrations.

With a 29-minute breakout time, it is critical to see the first signs of an attack early and to know which of your own tools or accounts are being used against you. Monitoring of endpoints, cloud and identity should be connected, and incident response plans should be practised. Policies should also cover how employees may use AI tools, regular awareness training about phone scams and fake CAPTCHA pages, and suppliers' security as part of the company's own risk.

## Final thoughts

Modern attacks succeed by **exploiting trust rather than technology**. A phone call to the help desk, a fake CAPTCHA, a stolen token or a compromised package can bypass expensive security tools, so people are now as important as technical controls.

One caveat: the report is published by a security vendor and is based on its own customers' data, so the numbers show what CrowdStrike sees, not the whole world. Its main message is still convincing.
