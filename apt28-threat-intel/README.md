# APT28 (Fancy Bear): threat intelligence report

**Type:** threat intelligence research · **Date:** November 2026 · **Author:** BlackWolfy
**Frameworks:** Lockheed Martin Cyber Kill Chain, MITRE ATT&CK (G0007, C0051)

> A research report on the Russian state-sponsored group APT28: who they are, what tools they use, how a typical intrusion unfolds, what skills the attacker and the defender need, and how organisations can defend themselves. Based only on public sources (government advisories, vendor reports, MITRE ATT&CK).

## Contents

1. [Introduction](#1-introduction)
2. [Organisation structure](#2-organisation-structure)
3. [Tools](#3-tools)
4. [Kill chain](#4-kill-chain)
5. [APT28 in Romania and Finland](#5-apt28-in-romania-and-finland)
6. [Recent activity (2025–2026)](#6-recent-activity-20252026)
7. [Skills needed by the attacker and the defender](#7-skills-needed-by-the-attacker-and-the-defender)
8. [Defending against APT28](#8-defending-against-apt28)
9. [Reflection](#9-reflection)
10. [References](#10-references)

## 1. Introduction

An Advanced Persistent Threat (APT) is a highly skilled attacker with a lot of resources (people, money and time). It uses several different ways to break into an organisation's network, stays hidden inside it for a long time, and uses this access to steal information or to disrupt the organisation's work. In practice, the term is used mostly for groups that act on behalf of a state, and their motivation is political, military or economic.

APT28 is a cyber-espionage group attributed to Russia's military intelligence service, the General Staff Main Intelligence Directorate (GRU), more precisely to its 85th Main Special Service Center (GTsSS), military unit 26165. Because every security vendor names groups differently, APT28 is also known as Fancy Bear, Sofacy, Sednit, Pawn Storm, STRONTIUM, Forest Blizzard, Tsar Team, TG-4127, IRON TWILIGHT, SNAKEMACKEREL, Swallowtail, Group 74, FROZENLAKE and GruesomeLarch (MITRE, 2026a).

MITRE describes the group as active since at least 2004, while the first large public report dated its observed activity back to 2007 (FireEye, 2014). APT28 collects intelligence that is useful mainly to a government: defence, foreign-policy and political information. It became widely known after the 2016 compromise of the US Democratic National Committee (DNC) and the leaking of the stolen data (FireEye, 2017). Since 2022 its operations have focused strongly on Ukraine and on the countries and companies that support Ukraine (CISA et al., 2025).

## 2. Organisation structure

APT28 is not an independent hacker group but a military unit. Unit 26165 carries out the espionage operations, and in some operations it has been assisted by GRU unit 74455, also known as Sandworm Team (MITRE, 2026a). In 2018 the US Department of Justice indicted seven GRU officers, five of them from unit 26165, for hacking anti-doping agencies (WADA, USADA), the OPCW, a Swiss chemical laboratory and a US nuclear company. The indictment shows a clear division of labour: some officers developed and managed malware, others ran the infrastructure, and a "close access" team travelled physically near the targets to break into their Wi-Fi networks when remote hacking failed (U.S. Department of Justice, 2018).

Technical evidence also points to an organised, state-employed workforce. In FireEye's sample set, 97% of the APT28 malware was compiled during the working week and 88% between 8 am and 6 pm Moscow time, and Russian-language build settings were used until 2013 (FireEye, 2014). The NSA and FBI linked APT28's Linux malware to the group through shared infrastructure: an IP address that Microsoft had already tied to STRONTIUM in 2019 was used to access a Drovorub command-and-control server (NSA & FBI, 2020).

APT28's work does not always end with stealing data. Stolen material has been published through false personas such as "Guccifer 2.0" (DNC leaks) and "Fancy Bears' Hack Team" (WADA leaks), and the group has used false hacktivist personas in disruptive attacks such as the one against the French broadcaster TV5Monde in 2015 (FireEye, 2017).

## 3. Tools

APT28 uses both its own malware and publicly available tools. Using public code such as Metasploit modules or PowerShell Empire makes development faster (FireEye, 2017).

| Tool | What it does |
|---|---|
| CORESHELL / GAMEFISH | First-stage downloader, usually installed by a malicious document; prepares the system for the main implant. |
| X-Agent (CHOPSTICK) | Modular second-stage remote access trojan for Windows, iOS and Unix-based systems; keylogging and file theft; newer versions use SSL/TLS. |
| XTunnel | Network tunnelling tool that gives the attacker a secure tunnel into the internal network (pivoting). |
| Zebrocy | Delivered by spear-phishing since late 2015; first runs `systeminfo`, `tasklist` and takes a screenshot, then steals files by extension. |
| LoJax | First UEFI rootkit found in the wild; a modified version of the legitimate LoJack (CompuTrace) anti-theft software, written into the SPI flash of the motherboard, so it survives OS reinstallation and disk replacement. |
| Drovorub | Linux toolset: implant, kernel-module rootkit, file-transfer/port-forwarding agent and C2 server; communicates with JSON over WebSockets and hides processes, files, network connections and itself. |

*Table 1. Main APT28 tools (FireEye, 2014, 2017; NCSC, 2018; ESET, 2018; NSA & FBI, 2020; MITRE, 2026a).*

Besides its own malware, APT28 uses many normal programs: open-source hacking tools and programs already built into Windows. Because these programs are legitimate, antivirus software usually does not block them, and the attacker's activity looks like the work of a normal administrator. This is called **living off the land**.

| Purpose | Software used by APT28 |
|---|---|
| Stealing passwords and hashes | Mimikatz (dumps passwords from memory); Responder (captures hashes on the local network); Get-GPPPassword.py (reads passwords saved in Group Policy); `reg save` (copies the SAM, SYSTEM and SECURITY hives) |
| Copying the Active Directory database | `ntdsutil` and `vssadmin` (copy NTDS.dit); ADExplorer and Certipy (read AD and certificate services) |
| Moving to other computers | Impacket and PsExec (remote commands over SMB); RDP; `netsh portproxy` |
| Running commands | PowerShell and cmd.exe; scheduled tasks (`schtasks`) for persistence |
| Packing and sending data out | WinRAR and `Compress-Archive` (often password-protected); OpenSSH; Google Drive; Microsoft Edge in hidden (headless) mode |
| Hiding traces | `wevtutil` (deletes event logs); `cipher.exe` (overwrites deleted data) |
| Hiding infrastructure | Tor and commercial VPNs; free web services such as Mockbin, webhook.site and ngrok |
| Physical / Wi-Fi attacks | Wi-Fi Pineapple, used to create a fake ("evil twin") access point and capture logins |

*Table 2. Public and legitimate software used by APT28 (MITRE, 2026a, 2026b; CISA et al., 2025).*

LoJax and Drovorub show that APT28 goes deeper than ordinary malware. LoJax lives in the firmware, below the operating system, and Drovorub hooks functions inside the Linux kernel, so normal live-response tools that ask the operating system what is running receive false answers. Writing such tools requires low-level programming in C/C++ and detailed knowledge of firmware and kernel internals (ESET, 2018; NSA & FBI, 2020).

**My assessment.** I believe the Russian state recruits highly skilled hackers, and that the line between state hackers and cyber criminals in Russia is blurred. A well-documented example is the cyber-crime group Evil Corp. Its leader, Maksim Yakubets, is wanted by the US Department of Justice with a $5 million bounty but lives freely in Russia. In 2024 the UK government stated that he had developed relationships with the FSB and the GRU, and the UK National Crime Agency described his father-in-law, a former FSB officer, as a key enabler of the relationship between Evil Corp and the Russian state (GOV.UK, 2024; The Register, 2024).

## 4. Kill chain

The Cyber Kill Chain divides an intrusion into seven stages: reconnaissance, weaponization, delivery, exploitation, installation, command and control (C2) and actions on objectives (Hutchins et al., 2011). MITRE ATT&CK describes 15 tactics that this group uses, from Reconnaissance to Impact (MITRE, 2026a). Figure 1 shows APT28's four typical ways of getting into a network and what usually happens after that.

![APT28 initial access paths](img/initial-access.png)

*Figure 1. APT28's four initial-access tactics and follow-on operations. Adapted from FireEye (2017).*

### Example: the Nearest Neighbor campaign (February 2022 – November 2024)

APT28 targeted organisations and people with expertise on Ukraine. Instead of attacking the target directly over the internet, it broke into organisations in nearby buildings and used them to reach the target's Wi-Fi network (Koessel et al., 2024).

| Stage | What APT28 did |
|---|---|
| 1. Reconnaissance | Chose a target with Ukraine expertise; obtained valid passwords by password spraying. Internet-facing services had MFA, but the enterprise Wi-Fi did not. |
| 2. Weaponization | Prepared a living-off-the-land toolset (PowerShell, cmd, built-in tools) and an exploit for CVE-2022-38028 instead of custom malware. |
| 3. Delivery | Compromised organisations in neighbouring buildings and searched for a dual-homed device (wired and wireless) within radio range of the target. |
| 4. Exploitation | Used the neighbour's laptop and the stolen credentials to join the target's Wi-Fi; exploited CVE-2022-38028 for privilege escalation. |
| 5. Installation | Ran PowerShell and cmd scripts, modified the Windows host firewall and set up an internal proxy instead of a classic implant. |
| 6. Command and control | Controlled hosts through RDP and SMB / Windows admin shares (C$, ADMIN$), routed through the compromised neighbouring networks. |
| 7. Actions on objectives | Dumped password hashes from NTDS (the AD database) and SAM via direct volume access; staged and archived data, exfiltrated it over a web service and removed traces. |

*Table 3. The Nearest Neighbor campaign mapped to the Cyber Kill Chain (Koessel et al., 2024; MITRE, 2026b).*

**Why SMB is such an attractive target (my assessment).** SMB is used everywhere inside an internal network: file shares, printers and administration all depend on it, and it is rarely filtered between internal computers. Once an attacker has administrator credentials, SMB and the admin shares let them copy tools to other machines and run them remotely, so one compromised account can quickly lead to the whole network. Credentials are easy to get with freely available tools such as Mimikatz, and stolen hashes can be reused directly over SMB with Pass the Hash, without cracking the password. This is why credential dumping and SMB lateral movement appear together in APT28's toolset.

Figure 2 shows the techniques MITRE attributes to APT28, grouped by ATT&CK tactic. Highlighted techniques were also used in the Nearest Neighbor campaign. A related study by Siukonen (2019, University of Jyväskylä) uses the Kill Chain together with the OODA loop to analyse the attacker's decision-making in APT operations.

![APT28 techniques by MITRE ATT&CK tactic](img/attack-matrix.png)

*Figure 2. APT28 techniques by MITRE ATT&CK tactic; highlighted = also used in the Nearest Neighbor campaign. Built from MITRE (2026a, 2026b).*

## 5. APT28 in Romania and Finland

**Romania.** In 2017 APT28 sent a phishing e-mail to the Romanian Ministry of Foreign Affairs that impersonated NATO. The attachment, "Trump's_Attack_on_Syria_English.docx", exploited two Microsoft Word zero-days to install GAMEFISH (Bing, 2017). Already in 2015, a Bitdefender investigation showed that Romania was one of APT28's primary targets: the group marked 1,287 Romanian IP addresses as vulnerable, and the infected machines were part of, or closely related to, the Romanian government (Benchea et al., 2015). Between 2022 and 2025 unit 26165 targeted logistics and technology companies that support Ukraine, and Romania is on the list of affected countries. In the same campaign the group accessed internet-connected cameras near border crossings and transport hubs: of over 10,000 cameras, 81% were in Ukraine and 9.9% in Romania, the second-largest share (CISA et al., 2025; RFE/RL, 2025). In 2026 Romanian transport and maritime companies were again among the targets of the PRISMEX campaign (Hacquebord & Kakara, 2026).

**Finland.** The Finnish Security and Intelligence Service (Supo) reported that most observed espionage attempts against Finland's foreign and security policy in 2016 were related to APT28, which made no particular effort to hide its activity (Chirgwin, 2017). In 2021 Supo described Finland as a continuous target of state-sponsored cyber espionage (Yle, 2021). The 2020 breach of the Finnish Parliament, however, was attributed to the Chinese group APT31, not to APT28 (The Record, 2021).

**My assessment.** Romania is currently a more attractive target than Finland because it borders Ukraine, hosts NATO forces and is a transit country for aid to Ukraine, which matches the group's current priorities. Since Finland joined NATO in 2023 and shares a long border with Russia, I expect it to become a more important target, even though there is less public reporting about APT28 activity there.

## 6. Recent activity (2025–2026)

- **LAMEHUG (2025).** CERT-UA found the first known APT28-linked malware that uses artificial intelligence. Instead of carrying ready-made commands, it asks a large language model (Qwen, via Hugging Face) to write the commands, then runs them to collect system information and steal documents (Lakshmanan, 2025).
- **Operation MacroMaze (Sep 2025 – Jan 2026).** Word documents with macros sent to organisations in Western and Central Europe; stolen data was sent out through webhook.site using a hidden Microsoft Edge window. Simple technology, but hard to detect because the traffic goes to a normal-looking website (Paganini, 2026).
- **PRISMEX (2026).** A campaign against Ukraine's defence supply chain and transport and logistics companies in Central and Eastern Europe. Office files exploited CVE-2026-21509 and very likely a zero-day (CVE-2026-21513); the malware hid code inside PNG images (steganography) and used cloud storage for C2 (Hacquebord & Kakara, 2026).

**My assessment.** APT28 combines old methods (phishing and Office macros) with new ones (AI and zero-days), and uses legitimate services such as Hugging Face, webhook.site and cloud storage so its traffic looks ordinary. For defenders, blocking "bad" websites is not enough: they have to watch for unusual behaviour on the endpoints themselves.

## 7. Skills needed by the attacker and the defender

| Attacker (APT28) | Defender |
|---|---|
| Social engineering: convincing spear-phishing lures and fake login pages | Security awareness, and a culture where users report suspicious e-mails without fear |
| Vulnerability research and exploit development, including zero-days | Vulnerability and patch management; threat intelligence on actively exploited CVEs |
| Low-level C/C++: firmware (LoJax) and Linux kernel rootkits (Drovorub) | Firmware security, Secure Boot and kernel module signing |
| Windows and Active Directory internals: credential dumping, pass-the-hash, living off the land | Log analysis with a SIEM and Sysmon, detection engineering, threat hunting |
| Network and wireless attacks: password spraying, Wi-Fi, proxies, tunnelling | Network monitoring (Snort, Suricata, Zeek), wireless security, segmentation |
| Operational security: false personas, shared infrastructure, encrypted C2 | Digital forensics and incident response, especially memory forensics with Volatility |
| Resources: state funding, time, money for exploits and stolen credentials | Deep knowledge of normal system behaviour to notice small anomalies |

*Table 4. Attacker skills compared with the skills the defender needs (FireEye, 2017; ESET, 2018; NSA & FBI, 2020; Koessel et al., 2024).*

**My assessment.** Money is a big advantage for the attacker: a state-funded group can buy exploits and stolen passwords and wait for the right moment. Defenders also need low-level skills and a very good understanding of how their systems normally behave. A good example is the XZ Utils backdoor (CVE-2024-3094): it was discovered only because an engineer noticed that SSH logins took about half a second longer than normal and investigated why (Freund, 2024).

## 8. Defending against APT28

- **Phishing and malicious documents:** disable Office macros where not needed, keep Office patched, layer phishing protection and train staff to report suspicious e-mails.
- **Stolen credentials:** enforce MFA on all remote access *and* on the enterprise Wi-Fi (Nearest Neighbor succeeded exactly where MFA was missing); detect password spraying.
- **Patching:** prioritise vulnerabilities APT28 is known to exploit, e.g. the zero-click Outlook flaw CVE-2023-23397 (Microsoft, 2023) and Roundcube and WinRAR vulnerabilities (CISA et al., 2025).
- **Application control and visibility:** AppLocker, hardened PowerShell, Sysmon, central log collection in a SIEM with long enough retention.
- **Firmware and kernel integrity:** UEFI Secure Boot in full mode, updated firmware, protected SPI flash, only signed kernel modules. This blocks LoJax and Drovorub persistence (ESET, 2018; NSA & FBI, 2020).
- **Rootkit detection:** rootkits lie to live-response tools, so use memory forensics (e.g. Volatility) and disk-image analysis when a compromise is suspected.
- **SMB and credentials:** block port 445 from the internet, disable SMBv1, require SMB signing, restrict admin shares and local admin rights (LAPS), protect LSASS with Credential Guard.
- **IoT and cameras:** change default passwords, update firmware, keep devices off the internet or in separate segments (CISA et al., 2025).

## 9. Reflection

I chose APT28 because it is a large, well-documented group with a direct impact on Europe. I did not know that it had tried to compromise a European foreign ministry by impersonating NATO. At the beginning it was difficult, because some sources said different things, so I relied mainly on official advisories and vendor reports.

This topic changed how I see attackers. I thought that hackers going physically close to a target only happened in films. Reading about the GRU "close access" team and the Nearest Neighbor campaign showed me that it is real.

**How I worked:** I wrote the analysis and assessments myself and used an AI assistant to help organise and proofread the text, find additional sources and format the tables. I designed the MITRE ATT&CK figure layout myself.

## 10. References

- Benchea, R., Vatamanu, C., Maximciuc, A., & Luncaşu, V. (2015). *APT28 under the scope.* Bitdefender. https://download.bitdefender.com/resources/media/materials/white-papers/en/Bitdefender_In-depth_analysis_of_APT28%E2%80%93The_Political_Cyber-Espionage.pdf
- Bing, C. (2017). DNC hackers impersonated NATO in attempt to hack Romanian government. CyberScoop. https://cyberscoop.com/dnc-hackers-impersonated-nato-attempt-hack-romanian-government/
- Chirgwin, R. (2017). Kremlin-backed APT28 doesn't even bother hiding its attacks, says Finnish secret police. The Register. https://www.theregister.com/security/2017/03/30/kremlin-backed-apt28-doesnt-even-bother-hiding-its-attacks-says-finnish-secret-police/1136351
- CISA, NSA, FBI et al. (2025). *Russian GRU targeting Western logistics entities and technology companies* (AA25-141A). https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-141a
- ESET. (2018). *LoJax: First UEFI rootkit found in the wild.* https://www.eset.com/me/whitepapers/lojax-first-uefi-rootkit-found-in-the-wild-courtesy-of-the-sednit-group/
- FireEye. (2014). *APT28: A window into Russia's cyber espionage operations?* https://cloud.google.com/blog/topics/threat-intelligence/apt28-a-window-into-russias-cyber-espionage-operations
- FireEye. (2017). *APT28: At the center of the storm.* https://services.google.com/fh/files/misc/apt28-at-the-center-of-the-storm.pdf
- Freund, A. (2024). Backdoor in upstream xz/liblzma leading to ssh server compromise. oss-security. https://www.openwall.com/lists/oss-security/2024/03/29/4
- GOV.UK. (2024). UK sanctions members of notorious Evil Corp cyber crime gang. https://www.gov.uk/government/news/uk-sanctions-members-of-notorious-evil-corp-cyber-crime-gang-after-lammy-calls-out-putins-mafia-state
- Hacquebord, F., & Kakara, H. (2026). Pawn Storm campaign deploys PRISMEX. Trend Micro. https://www.trendmicro.com/en/research/26/c/pawn-storm-targets-govt-infra.html
- Hutchins, E. M., Cloppert, M. J., & Amin, R. M. (2011). *Intelligence-driven computer network defense.* Lockheed Martin. https://www.lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Intel-Driven-Defense.pdf
- Koessel, S., Adair, S., & Lancaster, T. (2024). *The Nearest Neighbor Attack.* Volexity. https://www.volexity.com/blog/2024/11/22/the-nearest-neighbor-attack-how-a-russian-apt-weaponized-nearby-wifi-networks-for-covert-access/
- Lakshmanan, R. (2025). CERT-UA discovers LAMEHUG malware linked to APT28. The Hacker News. https://thehackernews.com/2025/07/cert-ua-discovers-lamehug-malware.html
- Microsoft. (2023). Guidance for investigating attacks using CVE-2023-23397. https://microsoft.com/en-us/security/blog/2023/03/24/guidance-for-investigating-attacks-using-cve-2023-23397/
- MITRE. (2026a). APT28 (G0007). https://attack.mitre.org/groups/G0007/
- MITRE. (2026b). APT28 Nearest Neighbor Campaign (C0051). https://attack.mitre.org/campaigns/C0051
- National Cyber Security Centre. (2018). *Indicators of compromise for malware used by APT28.* https://www.ncsc.gov.uk/files/NCSC_APT28.pdf
- NSA & FBI. (2020). *Russian GRU 85th GTsSS deploys previously undisclosed Drovorub malware.* https://media.defense.gov/2020/Aug/13/2002476465/-1/-1/0/CSA_DROVORUB_RUSSIAN_GRU_MALWARE_AUG_2020.PDF
- Paganini, P. (2026). Operation MacroMaze. Security Affairs. https://securityaffairs.com/188421/apt/operation-macromaze-apt28-exploits-webhooks-for-covert-data-exfiltration.html
- RFE/RL. (2025). Probe says Russian military hackers target Romanian surveillance cameras. https://www.rferl.org/a/russia-ukraine-romania-surveillance-aid-invasion-aid/33422306.html
- Siukonen, V. (2019). *APT-operaation inhimilliset tekijät* (Master's thesis). University of Jyväskylä. https://jyx.jyu.fi/bitstream/handle/123456789/64330/URN%3ANBN%3Afi%3Ajyu-201906042938.pdf
- The Record. (2021). Finland pins parliament hack on Chinese hacking group APT31. https://therecord.media/finland-pins-parliament-hack-on-chinese-hacking-group-apt31/
- The Register. (2024). Russia exploited Evil Corp relationship for NATO attacks. https://www.theregister.com/2024/10/01/evil_corp_russia_relationship/
- U.S. Department of Justice. (2018). U.S. charges Russian GRU officers with international hacking. https://www.justice.gov/opa/pr/us-charges-russian-gru-officers-international-hacking-and-related-influence-and
- Yle. (2021). Supo: Finland "continually targeted" by foreign cyber espionage. https://yle.fi/a/3-12117103
