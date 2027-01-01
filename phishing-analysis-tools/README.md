# Phishing Analysis Tools — Lab Write-Up

**Platform:** TryHackMe (SOC Level 1 — Phishing Analysis)  
**Focus:** Using dedicated email, IP, URL, and reputation lookup tools to investigate suspicious emails and three real-world phishing cases.

> **Note:** Live IPs, domains, and URLs from these cases are defanged (`[.]`, `hxxp`) for safety.

## Objectives
- Identify what information to collect during an email analysis
- Use specialized tools for effective email investigation
- Perform IP and URL analysis, including reputation lookups
- Investigate real-world phishing cases to strengthen analyst workflows
- ## Analysis Toolkit
- **Email Header Analysis:**
  - **Google Admin Toolbox (Messageheader):** Extracts sender IP, routing hops, delivery delays, and SPF/DKIM authentication results.
  - **Message Header Analyzer:** Parses raw email headers into a readable summary, received-headers table, and diagnostic report.
- **IP & URL Reputation Analysis:**
  - **IPinfo:** Retrieves geolocation, ASN, hostname, and organization ownership details for IP addresses.
  - **URLScan.io:** Safely simulates visiting a URL in a sandbox, capturing screenshots, redirects, HTTP transactions, and verdicts.
  - **Cisco Talos IP & Domain Reputation Center:** Checks sender/web reputation, email volume trends, content categories, and blocklist status.- **Email Body & URL Extraction:**
  - **Manual Link Inspection:** Right-clicking a button/link and selecting **Copy link address** (or inspecting raw HTML) to check the true destination without visiting it[cite: 18].
  - **URL Extraction Tools & CyberChef:** Automatically parses all embedded URLs from raw email content so hidden or obfuscated links aren't missed[cite: 18].
- **Attachment & File Hash Analysis:**
  - **`sha256sum` (Linux):** Safely generates the SHA256 hash of a suspicious attachment inside a lab or sandbox environment (`sha256sum shady_attachment.pdf`)[cite: 19].
  - **Cisco Talos File Reputation:** Looks up file hashes to identify malicious flags and detection aliases (e.g., `Phishing/PDF.Malurl.XG5`, `PDF.PhishingX-gen [Phish]`)[cite: 19].
  - **VirusTotal:** Checks file hashes, URLs, IPs, and domains across dozens of security vendors (e.g., `33/65` detections) and provides threat labels, categories, and behavior tags[cite: 20].- **All-in-One Phishing Investigation Platforms:**
  - **PhishTool:** Centralizes phishing triage by combining email metadata, rendered/raw HTML and source views, authentication results (`SPF`/`DKIM`/`DMARC`), transmission hops, embedded URL extraction, built-in **VirusTotal** lookups, and formal case resolution (disposition, flagged artifacts, classification codes, and analyst notes)[cite: 21, 22, 23].| **Phishing Analysis Tools** | Google Admin Toolbox (Messageheader), IPinfo, URLScan.io, Cisco Talos, CyberChef, VirusTotal, PhishTool, ANY.RUN (`CVE-2017-11882`) | [View Write-Up](./phishing-analysis-tools/README.md) |





## Investigation Log
| Case | Tools Used | Key Findings / Red Flags | Indicators (Defanged) | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| Case 1 (`Your Account Is on Hold`) | Thunderbird (`View -> Message Source`), link inspection | Brand impersonation (`Netflix`), lookalike sender domain (`gogolecloud[.]com`), missing spaces in subject line, mismatched `Return-Path` domain, shortened URL in CTA button | `10[.]197[.]37[.]234` (`Received: from`), `etekno[.]xyz` (`Return-Path`), `gogolecloud[.]com`, `hxxps://t[.]co/yuxfZmBKPg?amp=1` | `Phishing` |
| Case 2 (`Update Payment Details`) | ANY.RUN sandbox (Processes, Connections/DNS Requests) | Malicious PDF attachment masquerading as a Netflix payment update; classified as `Suspicious activity`; spawns embedded URL redirect | `Payment-updateid.pdf`, MD5: `4a2775eae2ebef41901a3f08d3b857c8`, `hxxps://lihi1[.]com/JqdmJ`, `35[.]244[.]149[.]249` | `Phishing / Suspicious` |
| Case 3 (`Excel Executable`) | ANY.RUN sandbox (Processes, More Info, Network/Threats) | Malicious `.xlsx` attachment exploiting `CVE-2017-11882` via `EQNEDT32.EXE` to download COVID-themed malware | `CBJ200620039539.xlsx`, `EQNEDT32.EXE`, `CVE-2017-11882`, `biz9holdings[.]com` | `Malicious` |

## Breakdown by Case

### ### Case 1: Your Account Is on Hold (Impersonated Netflix Billing Notice)
- **Tools Used:** Mozilla Thunderbird (`View -> Message Source` for raw headers and HTML inspection; safe link inspection on the CTA button).
- **Header / Sender Red Flags:**
  - **Brand Impersonation & Display Name Spoofing:** Displays as `Netflix` to impersonate a legitimate billing alert, while the actual sender uses a randomized string and a lookalike domain (`gogolecloud[.]com`).
  - **Subject Line Obfuscation:** `YourNetflixAccountisonHold` omits spaces to evade basic keyword-based spam filters.
  - **Intended Recipient:** `redacted@yahoo.com` (also used as a generic greeting in the email body).
  - **`Received: from` IP:** `10.197.37.234` (private RFC 1918 address logged in the header).
  - **`Return-Path` Mismatch:** Points to an unrelated domain of interest, `etekno[.]xyz`.
- **IP / URL / Reputation Findings:**
  - **Shortened URL:** The red **UPDATE ACCOUNT NOW** button conceals a shortened `t.co` redirect link: `hxxps://t[.]co/yuxfZmBKPg?amp=1`.
- **Action Taken / Remediation:**
  - Do not click the shortened link or submit payment/account credentials.
  - Block the sender domain (`gogolecloud[.]com`), `Return-Path` domain (`etekno[.]xyz`), and shortened URL (`hxxps://t[.]co/yuxfZmBKPg?amp=1`) at the email gateway and web proxy.
  - Search mail logs for other recipients targeted by `etekno[.]xyz` or `YourNetflixAccountisonHold`, and quarantine any matching messages.
```[cite: 23, 24]
### Case 2: Update Payment Details (Malicious PDF Attachment in ANY.RUN)
- **Tools Used:** **ANY.RUN** interactive malware sandbox (reviewing file behavior, process execution, and network/DNS connections).
- **Header / Attachment Red Flags:**
  - **Brand Impersonation:** Masquerades as a **Netflix** payment update notification delivered via a PDF attachment.
  - **Malicious Attachment:** `Payment-updateid.pdf` (MD5 hash: `4a2775eae2ebef41901a3f08d3b857c8`).
  - **Sandbox Verdict:** Classified by ANY.RUN as **`Suspicious activity`**.
- **IP / URL / Reputation Findings:**
  - **Embedded Malicious URL:** In the **Processes** tab, the PDF contains and invokes `hxxps://lihi1[.]com/JqdmJ`.
  - **Resolved IP:** In the **Connections / DNS Requests** tab, `lihi1[.]com` resolves to `35[.]244[.]149[.]249`.
- **Action Taken / Remediation:**
  - Do not open `Payment-updateid.pdf` or visit the embedded URL outside an isolated sandbox.
  - Add the MD5 hash (`4a2775eae2ebef41901a3f08d3b857c8`), URL (`hxxps://lihi1[.]com/JqdmJ`), domain (`lihi1[.]com`), and IP (`35[.]244[.]149[.]249`) to email gateway, web proxy, and EDR blocklists.
  - Check mail logs for any other messages containing this attachment hash and quarantine them.
```[cite: 25, 26]
### Case 3: Excel Executable (Malicious `.xlsx` & CVE-2017-11882 in ANY.RUN)
- **Tools Used:** **ANY.RUN** interactive malware sandbox (Processes, "More Info" menu, and network threat alerts).
- **Attachment & Execution Findings:**
  - **Malicious Attachment:** `CBJ200620039539.xlsx`.
  - **Suspicious Process Created:** `EQNEDT32.EXE` (Microsoft Equation Editor).
  - **Binary Path:** `C:\Program Files\Common Files\Microsoft Shared\...` *(paste full path from TryHackMe)*.
  - **Exploited Vulnerability:** **`CVE-2017-11882`** (Microsoft Office Equation Editor memory corruption vulnerability).
- **Network / Threat Indicators:**
  - **Malware Download Domain:** `biz9holdings[.]com` (serves COVID-themed malware).
  - **Associated Network Threat:** `ET INFO Suspicious GET Request with Possible CO...` *(paste full alert name from TryHackMe)*.
- **Action Taken / Remediation:**
  - Do not open `CBJ200620039539.xlsx` or allow `EQNEDT32.EXE` execution outside an isolated sandbox.
  - Block `biz9holdings[.]com` at the DNS/web proxy and email gateway.
  - Ensure Microsoft Office is patched against `CVE-2017-11882` (or disable `EQNEDT32.EXE`), and hunt endpoint/network logs for any `EQNEDT32.EXE` child processes or requests to `biz9holdings[.]com`.
```[cite: 27, 28, 29]


