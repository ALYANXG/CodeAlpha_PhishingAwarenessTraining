# Google Forms Quiz — Ready-to-Import Question Bank

Use this question bank directly inside **Google Forms** (Settings -> **Make this a quiz** -> assign **1 point** per question, **15 points total**, passing threshold **12 / 15 = 80%**).

## Recommended Google Forms Visual Theme (No Blue)
- **Theme Color:** `#B68A56` (Warm Camel) or `#7D5A33` (Bronze)
- **Background Color:** `#F6F1E8` (Warm Cream) or `#EAE0D0` (Sand)
- **Font Style:** Basic (Header: 20pt bold, Questions: 12pt)
- **Settings:** Limit to 1 response (optional), collect email address, release grade immediately after submission, show missed questions and answer feedback.

---

### Question 1 (Multiple Choice — 1 pt)
**Prompt:** In the link `https://payroll.company.com.verify-login-check.top/auth`, which domain actually owns the webpage?
- A) `payroll.company.com`
- B) `company.com`
- C) `verify-login-check.top` *(Correct)*
- D) `auth`

**Feedback:** Read every URL right-to-left starting at the first single slash (`/`). `payroll.company.com` is just a decoy subdomain created under `verify-login-check.top`.

---

### Question 2 (Multiple Choice — 1 pt)
**Prompt:** Does seeing a padlock icon and `https://` mean a login website is genuine?
- A) Yes, browsers block fake sites from getting HTTPS certificates.
- B) No, attackers routinely obtain free HTTPS certificates for phishing sites. *(Correct)*
- C) Yes, as long as the page shows the company logo.
- D) Only when opened inside a mobile browser.

**Feedback:** HTTPS protects data in transit between your device and the server, even when that server belongs to an attacker.

---

### Question 3 (Multiple Choice — 1 pt)
**Prompt:** A regular supplier sends an email asking you to switch tomorrow's payment to a new bank account. What is the safest response?
- A) Reply to the email and ask them to confirm the change.
- B) Compare their email signature and logo against last month's invoice.
- C) Call the supplier using a verified phone number already saved in your internal vendor file. *(Correct)*
- D) Send half the amount first to test the new account.

**Feedback:** Out-of-band confirmation via a previously trusted phone number stops Business Email Compromise (BEC) even when the vendor's real email thread is hijacked.

---

### Question 4 (Multiple Choice — 1 pt)
**Prompt:** Why should you check the `Reply-To` address on unexpected finance or HR emails?
- A) It confirms whether an attachment passed antivirus scanning.
- B) It reveals whether your reply is routed to a different mailbox than the displayed sender. *(Correct)*
- C) It proves the sender used DMARC enforcement.
- D) It hides your own corporate email address.

**Feedback:** Attackers spoof trusted `From` display names while pointing `Reply-To` at a personal webmail account under their control.

---

### Question 5 (Multiple Choice — 1 pt)
**Prompt:** Why is an attachment named `Salary_Review.pdf.html` risky?
- A) HTML files permanently corrupt PDF readers.
- B) The real extension is `.html`, which opens a webpage capable of mimicking a login form locally. *(Correct)*
- C) It can only open on Linux systems.
- D) Windows deletes the file immediately on download.

**Feedback:** Only the final file extension controls what opens. Enable "File name extensions" in Windows File Explorer to expose double extensions.

---

### Question 6 (Multiple Choice — 1 pt)
**Prompt:** Which attack embeds malicious links inside QR codes inside emails or PDFs?
- A) Whaling
- B) Quishing *(Correct)*
- C) Spoofing
- D) Pharming

**Feedback:** QR code phishing ("quishing") hides links from text-based email scanners and steers users to mobile screens where URLs are harder to inspect.

---

### Question 7 (Multiple Choice — 1 pt)
**Prompt:** Which email authentication standard lets domain owners instruct mail servers to quarantine or reject spoofed mail?
- A) SMTP
- B) IMAP
- C) DMARC *(Correct)*
- D) CSS

**Feedback:** DMARC builds on SPF and DKIM verification checks to enforce a policy (`none`, `quarantine`, or `reject`).

---

### Question 8 (Multiple Choice — 1 pt)
**Prompt:** Someone calls claiming to be from the IT Helpdesk and asks for the 6-digit MFA code just sent to your phone. What should you do?
- A) Give them the code quickly so they can secure your account.
- B) Send the code by SMS instead of reading it aloud.
- C) Hang up and call IT back through the official internal company directory. *(Correct)*
- D) Read only the first three digits.

**Feedback:** Real IT and Security staff never request your password or one-time MFA codes over phone, email, or chat.

---

### Question 9 (Multiple Choice — 1 pt)
**Prompt:** In `https://portal.bank.com@evil-login.net/home`, where does the browser actually connect?
- A) `portal.bank.com`
- B) `bank.com`
- C) `evil-login.net` *(Correct)*
- D) Neither host

**Feedback:** Text before `@` in a URL authority component is interpreted as optional userinfo and ignored for routing; the destination host is `evil-login.net`.

---

### Question 10 (Multiple Choice — 1 pt)
**Prompt:** How does a password manager help defend against pixel-perfect cloned login pages?
- A) It disables all email attachments.
- B) It refuses to autofill saved credentials when the actual domain does not match. *(Correct)*
- C) It automatically scans sender IP reputation.
- D) It converts every link into plain text.

**Feedback:** If your password manager stays blank on a familiar login screen, stop immediately and check the address bar.

---

### Question 11 (Multiple Choice — 1 pt)
**Prompt:** What makes the 2019 Toyota Boshoku $37 million BEC incident notable for office staff?
- A) It relied on a physical USB drop in the parking lot.
- B) It succeeded through plain business email requesting changed bank details — without malware. *(Correct)*
- C) It compromised only personal social media accounts.
- D) It was stopped by an outdated antivirus update.

**Feedback:** Social engineering targeting payment processes bypasses traditional antivirus and link filters completely.

---

### Question 12 (Multiple Choice — 1 pt)
**Prompt:** Which psychological tactic is an attacker using with the subject line: `URGENT: Account Deleted in 30 Minutes`?
- A) Reciprocity
- B) Urgency and fear *(Correct)*
- C) Social proof
- D) Humility

**Feedback:** Short deadlines and threats of loss pressure targets to click before pausing to inspect sender headers or verify out-of-band.

---

### Question 13 (Multiple Choice — 1 pt)
**Prompt:** What is the main risk of an illicit OAuth consent prompt on a real Microsoft or Google domain?
- A) It steals your laptop Wi-Fi password only.
- B) It grants a third-party app ongoing mailbox or file permissions even without capturing your password. *(Correct)*
- C) It turns off your monitor brightness.
- D) It only affects offline Word documents.

**Feedback:** Always review publisher verification and requested permission scopes (`Mail.Read`, `Files.ReadWrite.All`) before approving app access.

---

### Question 14 (Multiple Choice — 1 pt)
**Prompt:** You clicked a phishing link and typed your work password before realizing something looked wrong. What should you do first?
- A) Delete the email quietly and hope nothing happens.
- B) Change your password from a clean device and notify IT/Security immediately without deleting the email. *(Correct)*
- C) Forward the phishing link to coworkers so they can check it too.
- D) Wait 48 hours to see if suspicious emails appear.

**Feedback:** Keeping the original email intact preserves headers for blocking the campaign, and immediate reporting lets Security revoke active sessions fast.

---

### Question 15 (Multiple Choice — 1 pt)
**Prompt:** Which habit gives the strongest daily protection against unexpected account alerts?
- A) Replying to ask the sender for proof of identity.
- B) Opening every alert in incognito mode.
- C) Ignoring email links and navigating via your own saved bookmark or typed URL. *(Correct)*
- D) Clicking quickly before the alert expires.

**Feedback:** Going directly to a trusted bookmark removes fake links from the login path altogether.
