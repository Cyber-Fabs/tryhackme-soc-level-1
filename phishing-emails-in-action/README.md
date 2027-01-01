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
| Sample 2 (`Track Your Package`) | Distribution Center / Fake Shipping Notification | Spoofed display name, misleading tracking-number hyperlink, embedded tracking pixel, auto-blocked images/links | `hxxp://devret[.]xyz/4833mt11254939vf6888zq22032si1269du1508rr` (pixel: `hxxp://devret[.]xyz/Creatives/Tracking.png`, sender: `beginpro[.]club`) | `Phishing` |
| Sample 3 (`Download Document Here`) | Citrix / OneDrive / Adobe / Outlook (Fake Fax) | Artificial urgency (same-day expiration), layered brand impersonation, multi-stage URL redirection, fake login portal, formatting/grammar errors | `hxxp://bdkmotorsport[.]com/wp-duua` (sender: `nirb@profilty[.]com`) | `Phishing` |
| Sample 4 (`Your Account Is on Hold`) | Netflix (`Netllx`) / Billing Issue | Spoofed display name with typo (`Netllx`), unrelated sender domain, BCC recipient, urgency lure, malicious PDF attachment with embedded link, atypical phone number | PDF attachment (`Payment update...pdf`) with embedded `Update Payment Account` link (sender: `z99@musacombi[.]online`) | `Phishing` |
| Sample 5 (`Scheduled Shipment`) | DHL Express / Shipping Notice | Spoofed display name, unrelated sender domain (`.de`), conflicting geographical/language markers (Germany, India, Mandarin), malicious `.xlsx` attachment dropping executable | `.xlsx` attachment → `regasms.exe` (`C:\Users\admin\AppData\Roaming\regasms.exe`, sender: `info@glamcarcompany[.]de`) | `Phishing` |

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
  - ### Sample 2: Track Your Package (Fake Shipping Notification)
- **Social Engineering Tactic:** Urgency and curiosity—uses a fake tracking number (`# LZ8942357486EN`) to mimic a formal delivery notice and pressure the recipient into clicking to check their package status.
- **Header / Sender Red Flags:**
  - **Display Name Spoofing:** Displays as `Distribution Center`, while the actual sender address is an unrelated domain (`contact@beginpro[.]club`).
  - **Provider Flagging:** Automatically routed to `Yahoo/Spam` with images and links disabled for security.
- **Body / Link / Attachment Findings:**
  - **Link Manipulation:** The visible display text (`Track your package: # LZ8942357486EN`) masks a malicious raw HTML destination (`hxxp://devret[.]xyz/4833mt11254939vf6888zq22032si1269du1508rr`).
  - **Tracking Pixel (`Tracking.png`):** Embeds an image from `hxxp://devret[.]xyz/Creatives/Tracking.png` (along with a hidden `0px x 0px` `display:none;` pixel) designed to notify the attacker's server the moment the email is opened.
  - **Image Map Redirects:** Uses HTML `<map>` areas over images (including `unsub.png`) to route clicks to additional `devret[.]xyz` URLs.
- **Action Taken / Remediation:**
  - Do not load images, click the tracking link, or click the fake unsubscribe link (doing so confirms an active inbox).
  - Block the sender domain (`beginpro[.]club`) and the payload/tracking domain (`devret[.]xyz`) at the email gateway and web proxy.
  - Search mail logs to purge similar messages and identify any users who may have clicked or rendered the external images.[cite: 12, 13]
  - ### Sample 3: Download Document Here (Multi-Stage Credential Harvesting)
- **Social Engineering Tactic:** Artificial urgency and brand trust—claims a new 4.6 MB fax document was shared via **Citrix Attachments** with a same-day expiration date (`July 15, 2021`), pressuring the victim to act quickly[cite: 10].
- **Header / Sender Red Flags:**
  - **Sender / Signature Mismatch:** Sent from `Nir Barak <nirb@profilty[.]com>`, yet signed off as `Martin Rivera` at the bottom of the email[cite: 10].
  - **Unusual Subject Line:** References a claim and entity (`RE: Claim #:HBD-4636 |> FSG Realty Holdings LLC | HBD100396391 6/25/20`) with a much older date (`6/25/20`) than the send date (`7/15/2021`)[cite: 10].
- **Body / Link / Attachment Findings:**
  - **Multi-Stage Redirection Chain:** Clicking **Download Document Here** redirects through a fake **OneDrive** page before landing on a fake **Adobe Document Cloud** portal hosted on a suspicious URL (`hxxp://bdkmotorsport[.]com/wp-duua`)[cite: 11, 12].
  - **Nonsensical Wording & Formatting:** The fake Adobe page uses awkward phrasing (*"To read the document, please enter with the valid email credentials that this file was sent to"*) and prompts the user to sign in via Outlook, Office365, or Other Mail[cite: 11].
  - **Credential Harvesting Portal:** Selecting **Outlook** opens a spoofed login prompt that returns a generic `"InValid Credentials"` error even for valid inputs, because the form simply exfiltrates credentials directly to the attacker's server[cite: 12].
- **Action Taken / Remediation:**
  - Do not enter credentials or interact with any links in the redirection chain.
  - Block the sender domain (`profilty[.]com`) and malicious hosting domain (`bdkmotorsport[.]com`) at the email gateway and web proxy.
  - If a user submitted credentials, reset their password immediately, revoke active sessions, verify MFA is enabled, and check mail/proxy logs for additional victims[cite: 10, 11, 12].
  - ### Sample 4: Your Account Is on Hold (Fake Netflix Billing & Malicious Attachment)
- **Social Engineering Tactic:** Urgency and account-loss fear—claims the recipient's account is suspended/on hold due to a billing issue to pressure them into opening the attached PDF right away[cite: 13].
- **Header / Sender Red Flags:**
  - **Display Name Spoofing & Typos:** Displays as `Netllx billing` (misspelled `Netllx` instead of `Netflix`) with the subject `Netllx ID Suspended`, while the actual sender address is `z99@musacombi[.]online`[cite: 13].
  - **Recipient Field:** Delivered via `Bcc:` rather than a direct `To:` address[cite: 13].
- **Body / Link / Attachment Findings:**
  - **Brand Impersonation & Trust Signals:** Uses rendered HTML, Netflix logos, and a legitimate Netflix Help Center URL (`help.netflix[.]com`) to appear credible[cite: 13, 14].
  - **Atypical Contact Info:** Includes an unusual phone number format (`007-808-321-2130`)[cite: 14].
  - **Attachment Manipulation:** Instead of placing the malicious link directly in the email body (to help evade standard email filters), the attacker attaches a PDF (`Payment update...pdf`) containing an embedded **Update Payment Account** link that redirects to a non-Netflix domain[cite: 13, 14].
- **Action Taken / Remediation:**
  - Do not open the PDF attachment or click the embedded link.
  - Block the sender domain (`musacombi[.]online`) and quarantine matching emails with the suspicious PDF attachment at the email gateway.
  - Analyze the PDF safely in an isolated sandbox to extract the final embedded URL indicator, and check mail logs for any affected recipients.
  - ### Sample 5: Scheduled Shipment (Fake DHL Express & Malicious Excel Attachment)
- **Social Engineering Tactic:** Brand impersonation and routine business lure—claims a courier shipment was scheduled with **DHL Express** (`CBJ200620039539`) to trick the victim into opening the attached invoice[cite: 15].
- **Header / Sender Red Flags:**
  - **Display Name Spoofing:** Displays as `DHL Express`, while the actual sender address is an unrelated German domain (`info@glamcarcompany[.]de`)[cite: 15].
- **Body / Link / Attachment Findings:**
  - **Conflicting Geographical & Language Markers:** The sender uses a `.de` (Germany) domain, the invoice is addressed to Kolhapur (India), and the spreadsheet content is written in Mandarin[cite: 16].
  - **Malicious `.xlsx` Attachment:** Contains a single clickable link disguised with a prompt to *"TO TRANSLATE LANGUAGE KINDLY CLICK ENABLE EDITING ABOVE"*[cite: 16].
  - **Executable Payload (`regasms.exe`):** Clicking the link attempts to download and execute `regasms.exe` from `C:\Users\admin\AppData\Roaming\regasms.exe`[cite: 16, 17]. Although it triggered a 16-bit MS-DOS Subsystem error in the lab environment, successful execution could establish persistence, exfiltrate data, or deploy ransomware[cite: 16, 17].
- **Action Taken / Remediation:**
  - Do not open the `.xlsx` attachment or enable editing/macros.
  - Block the sender domain (`glamcarcompany[.]de`) and quarantine matching emails with the suspicious spreadsheet at the email gateway.
  - Add `regasms.exe` (and its file hash if extracted) to endpoint detection/blocklists, and check endpoint/mail logs for any signs of execution in `AppData\Roaming\`.

