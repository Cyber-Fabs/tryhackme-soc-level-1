# Phishing Emails in Action — Lab Write-Up

**Platform:** TryHackMe (SOC Level 1 — Phishing Analysis)  
**Focus:** Practical investigation of real-world phishing emails—deconstructing how attackers mimic legitimate communications through social engineering, link manipulation, tracking pixels, credential harvesting, and attachment manipulation.

> **Note:** Live IPs, domains, and URLs from these samples are defanged (`[.]`, `hxxp`) for safety. Active quiz answers and flags are omitted.

## Objectives
- Identify common social engineering tactics used in phishing
- Analyze red flags contained within phishing emails
- Detect link manipulation and tracking pixels
- Deconstruct credential harvesting and attachment manipulation

## Sample Analysis Log

| Sample | Spoofed Brand / Lure | Key Red Flags | Link / Attachment Indicators (Defanged) | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| Sample 1 (`Cancel Your Order`) | PayPal / Fake $120 Gift Card Receipt | Spoofed `From` display name, gibberish sender address, unusual `To` address, urgency lure, shortened URL | `hxxps://is[.]gd/6oCJ4m?#-u7g?ah7Je1` (sender: `sultanbogor[.]com`) | `Phishing` |
| Sample 2 | `TBD` | `TBD` | `TBD` | `Phishing` |

## Breakdown by Sample
### Sample 1: Cancel Your Order (Fake PayPal Receipt)
- **Social Engineering Tactic:** Urgency and fear of an unauthorized charge—claims a $120.00 USD payment was sent to "Amazing Stuff" for gift cards, prompting the victim to click **Cancel the order** right away.
- **Header / Sender Red Flags:**
  - **Display Name Spoofing:** Shows `service@paypal.com`, but the actual underlying sender address is a random/gibberish address on an unrelated domain (`noreplyexmhwje9hhzdglnve9ml1xqzypnedg51ny7yleqejbwe@sultanbogor[.]com`).
  - **Unusual Recipient (`To`):** Sent to an abnormal Yahoo-related address (`0008812034377940108id@mail.info.cnsmr.sg3.yahoo[.]net`) rather than a standard user inbox.
  - **Generic Greeting:** Addresses the recipient as `"Hello Customer,"` instead of by name.
- **Body / Link / Attachment Findings:**
  - **Branded HTML Impersonation:** Uses PayPal styling and layout to look authentic, with no file attachments—the only interactive element is the **Cancel the order** CTA button.
  - **URL Shortening / Obfuscation:** Inspecting the raw HTML reveals the button's `href` points to a shortened link (`hxxps://is[.]gd/6oCJ4m?#-u7g?ah7Je1`) to hide the true destination.
  - **Safe Inspection:** Checked the shortened URL via **WhereGoes** instead of visiting it directly.
- **Action Taken / Remediation:**
  - Do not click the link or reply.
  - Block/flag the sender domain (`sultanbogor[.]com`) and the shortened URL indicator at the email gateway/proxy.
  - Purge matching messages from user mailboxes and check mail logs to see if any other recipients interacted with the link.

