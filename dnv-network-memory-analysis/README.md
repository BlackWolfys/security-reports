# Network and memory forensics: DNV Cyber challenges

**Type:** network forensics, memory forensics · **Date:** November 2026 · **Author:** BlackWolfy
**Challenges:** *Phishcap* (network) and *Bad Memories* (memory) from DNV Cyber
**Tools:** Wireshark, tshark, openssl, CyberChef, Volatility 3, PyRDP, Python (Pillow), strings, grep

> A summary of how I investigated two forensic challenges: a packet capture of a full multi-stage intrusion, and a 1 GB Windows memory image. **The challenges belong to DNV Cyber, so this write-up describes my method and findings but contains no flags, keys, passwords or step-by-step answers.** The full report is available on request.

## Approach

- **Evidence integrity first:** I hashed every evidence file (SHA-256) before and after the analysis, so anyone can verify the evidence was not changed.
- **No evidence to third parties:** I did not upload captures, memory images or extracted files to any online or AI service.
- **Every finding proven twice:** each conclusion is backed by at least two independent artefacts (for example a command history *and* a file system record).
- **Everything mapped to MITRE ATT&CK**, with a timeline and a list of indicators of compromise (IOCs).

## Part 1: Phishcap, network forensics

A packet capture (~35,000 packets) of a company network where something had gone wrong. I reconstructed the whole attack chain from the traffic alone:

| # | What the attacker did | How I found it | MITRE ATT&CK |
|---|---|---|---|
| 1 | Phishing document downloaded and opened | HTTP objects from the attacker's domain | T1566 |
| 2 | Plain-text PowerShell reverse shell on port 443 | Follow TCP stream: port 443 but no TLS | T1059.001, T1071 |
| 3 | Domain and group reconnaissance | Commands visible in the shell | T1087, T1482 |
| 4 | A document exfiltrated **hidden inside ping packets** | Extracted ICMP payloads with tshark, rebuilt the file with `xxd` | T1048 |
| 5 | Internal port scan | Shell output and scan traffic | T1046 |
| 6 | Privilege escalation by replacing a weakly-permissioned service binary | PowerUp output, service stop/rename/start sequence | T1574.010 |
| 7 | Second shell as SYSTEM, **obfuscated** (code hidden as CJK characters via UTF-16) and **encrypted** (RC4 over Base64) | Reversed the encoding, recognised RC4 from the key-scheduling code, decrypted the C2 channel in CyberChef | T1027, T1573.001 |
| 8 | Credential and certificate theft with Mimikatz | Decrypted C2 commands; exported the stolen certificate from SMB traffic | T1003.001, T1552.004 |
| 9 | Reverse SSH tunnel through the firewall | `plink` command in the decrypted channel | T1572 |
| 10 | RDP login to an industrial control (ICS) server and **sabotage of the process** | Decrypted RDP with the stolen private key, replayed the session as video | T1021.001, T1078; ICS: Inhibit Response Function |

### Fixing the replay tool (PyRDP)

To see what the attacker did on the ICS server, I had to replay the decrypted RDP session as video with PyRDP. It did not work on a current Linux system (Python 3.13, FFmpeg 7): the video stayed on the Windows welcome screen or was mostly black.

I read the error messages, traced each one into the PyRDP source code and the Microsoft RDP specifications ([MS-RDPBCGR], [MS-RDPEGDI]), and patched **seven bugs** one by one:

| Problem | Cause |
|---|---|
| Install fails | Old pinned PyAV does not build with FFmpeg 7 |
| `ImportError` | `typing.io` was removed in Python 3.13 |
| Video stuck on "Welcome" | New PyAV forbids changing the video size after the encoder starts |
| Large black areas | Fast-path update fragments (FIRST/NEXT/LAST) were drawn separately instead of joined |
| Crash on drawing | Missing bitmap-cache entry was not checked |
| Corrupted drawing orders | Parser ignored the secondary-order length field, so the next orders were read from the wrong offset |
| Missing text | Glyph cache format check was always true, so glyphs were parsed in the wrong revision |

After the last fix the player ran with zero errors and the full screen was readable, which showed exactly which controls the attacker switched off.

### Recommendations

Phishing awareness and blocking internet macros; upgrade the unsupported Windows 7; fix service permissions; disable WDigest and enable LSA protection and Credential Guard; egress filtering for large ICMP payloads, SSH and unusual ports from workstations; application allowlisting for PowerShell, `csc.exe` and `plink.exe`; reset the compromised account and revoke the stolen RDP certificate.

## Part 2: Bad Memories, memory forensics

A 1 GB memory image of a Windows 7 machine whose user reported lost files, a lost design and slow startup with black windows.

**Profiling the system:** `windows.info`, `windows.pstree` and `windows.cmdline` to see what was running (Paint, Notepad, a console, an SSH server and the memory acquisition tool).

**Recovering a deleted file.** Volatility's console-history plugins do not support this Windows build, so I dumped the console host process and searched its memory for the command history, which showed a file being listed and then deleted. The file was gone from `filescan`, but because it was small, NTFS had stored its content **inside the MFT record** (resident data, similar to how a Linux inode describes a file). With `windows.mftscan.ResidentData` I found both Recycle Bin records: `$I` (original path, size and deletion time, which matched the console history exactly) and `$R` (the content), then decoded it.

**Recovering an image from a process's memory.** Paint keeps the canvas in RAM as raw pixels with no file header. I dumped the Paint process and wrote a short Python script that:
1. searched for long runs of white (`FF FF FF`) bytes to find the canvas,
2. rendered the bytes as images at many candidate widths and pixel formats until the picture became straight and readable,
3. identified the format as a 24-bit, bottom-up Windows bitmap.

The recovered picture's size matched the original file seen in the command history.

**Hunting persistence.** To explain the slow startup, I checked the usual autostart locations one by one, and documented the negative results too: startup folders, the user's `Run` and `RunOnce` keys, scheduled tasks, a suspicious-looking `svchost.exe` (explained as a side effect of the memory capture), `malfind` hits (false positives) and WMI event subscriptions. The answer was in the machine-wide `Run` key: dozens of fake autostart entries that Windows tried to launch at every logon (T1547.001).

## What I learned

- Port 443 does not mean encrypted, and Base64 does not mean protected: look at the actual bytes.
- Attackers hide data in places nobody inspects, like ping payloads.
- Deleted does not mean gone: small files survive inside the MFT, and open documents survive in process memory.
- When a tool fails, reading its source code and the protocol specification can turn a dead end into the key finding.
- Negative results are evidence too, and they belong in the report.
