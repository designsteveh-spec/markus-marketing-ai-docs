# Privacy Policy

**Effective date:** July 7, 2026  
**Applies to:** Markus — AI Marketing Employee (desktop software)

This Privacy Policy explains how **Markus** handles information. Because Markus is **local-first**, most "processing" happens **on your computer**, under **your control**.

> **Summary:** We do not run a cloud backend that stores your posts, credentials, or ledgers in the standard Markus architecture. **You** are responsible for data on your device and for what you send to third parties.

---

## 1. Who we are

"**We**," "**us**," and "**our**" refer to the developers and licensors of Markus. Markus is distributed as desktop software; we do not provide a multi-tenant hosted marketing platform for your operational data.

For privacy inquiries, contact us via the [markus-marketing-ai-docs](https://github.com/designsteveh-spec/markus-marketing-ai-docs) repository.

---

## 2. Scope

This policy covers:

- The Markus desktop application (Tauri + local Python sidecar)
- Official documentation and legal materials in this repository
- License validation or update checks **if and when** implemented (see §6)

This policy does **not** govern third-party websites (Reddit, X, Google, etc.) — their policies apply when you use their services through Markus.

---

## 3. Information stored locally (on your PC)

By design, Markus stores operational data **on your machine**, including but not limited to:

| Data type | Typical location | Controlled by |
|-----------|------------------|---------------|
| Product and agent configuration | Local SQLite database | **You** |
| Posting / promoter / engagement / outreach ledgers | Local SQLite | **You** |
| Draft content and topic summaries | Local SQLite / app memory | **You** |
| Browser session profiles (Chrome) | Local profile directories | **You** |
| Credentials (production target) | Windows Credential Locker (keyring) | **You** |
| Credentials (development) | `.env` file in install directory | **You** — **never share or commit** |
| Downloaded Ollama models | Ollama cache on your PC | **You** |
| Media assets (images, GIFs) | Local `media/` paths | **You** |
| Theme and UI preferences | Browser localStorage | **You** |

**We do not receive this data automatically** unless you explicitly send it to us (e.g. support request, crash report if you opt in, or future telemetry you enable).

**You** are responsible for:

- Securing your device
- Backing up or deleting local databases
- Compliance with privacy laws for any personal data **you** process (e.g. email addresses in outreach lists)

---

## 4. Information you send to third parties

When Markus runs, **you** (through the Software) may send data to:

- **Social platforms** (posts, replies, profile actions)
- **Email servers** (SMTP/IMAP — message content and recipient addresses)
- **Ollama** (local inference — prompts stay on localhost unless you reconfigure)
- **Pexels** (optional API — image search queries and API key from your `.env`)
- **Google / platform OAuth** (during login flows in **your** browser profile)

We do not intercept or store these transmissions on our servers in the local-first model. **Third-party privacy policies apply.**

---

## 5. Information we may collect

### 5.1 Currently (local-first v1)

In the standard local-first deployment:

- **We do not collect** your marketing content, credentials, or ledgers centrally
- **We do not sell** your personal data
- **We do not use** your content to train our models (AI runs locally via Ollama on your hardware)

### 5.2 If you contact us

If you email us, open a GitHub issue, or request support, we receive whatever information **you choose to send** (logs, screenshots, descriptions). Do **not** send passwords or full credential files.

### 5.3 Future: license, updates, and optional telemetry

Future versions may:

- Validate license keys against a **license server** (may transmit license identifier, app version, anonymous device fingerprint — details will be disclosed before activation)
- Check for **software updates** (may transmit version and OS type)

We will update this policy before enabling any network feature that collects personal data. **Optional telemetry will be off by default** unless explicitly stated otherwise at launch.

---

## 6. Cookies and tracking

The Markus desktop app does not use advertising cookies. Embedded web views (WebView2) may use local storage for UI state.

Third-party sites opened in automation browsers use **their** cookies under **your** logged-in sessions — managed locally in Chrome profiles on your PC.

---

## 7. Data retention

| Location | Retention |
|----------|-----------|
| Your PC (SQLite, profiles, media) | Until **you** delete it or uninstall Markus |
| Our support inbox / GitHub issues | As long as needed to resolve inquiries, unless you request deletion |
| Future license servers | As stated in updated policy when launched |

---

## 8. Your rights

Depending on your jurisdiction (GDPR, CCPA, etc.), you may have rights to access, correct, delete, or port personal data.

Because Markus stores data **locally**:

- **Access / export:** Use local files, SQLite tools, or in-app export features (when available)
- **Deletion:** Uninstall Markus and delete `data/`, profile folders, and `.env`
- **Requests to us:** Contact us for data we hold from support correspondence only

**We cannot delete data we never collected** (e.g. your local ledger) — that remains under your control.

---

## 9. Children

Markus is not intended for users under **18**. We do not knowingly collect information from children.

---

## 10. International users

Markus may be used globally. **You** are responsible for ensuring your use complies with local laws (data protection, marketing, electronic communications).

Data processed on your device stays on your device unless **you** transmit it elsewhere.

---

## 11. Security

See [Data & Security](./DATA-AND-SECURITY.md). No system is perfectly secure. **You** must protect your PC, credentials, and backups.

We are **not** liable for unauthorized access to data stored locally on your machine.

---

## 12. Changes to this policy

We may update this Privacy Policy. The effective date at the top will change. Material updates will be published in this repository.

---

## 13. Contact

Privacy questions: open an issue at [github.com/designsteveh-spec/markus-marketing-ai-docs](https://github.com/designsteveh-spec/markus-marketing-ai-docs).

---

**Remember: Markus is local-first. Your data is your responsibility. Review the [Disclaimer](./DISCLAIMER.md) before use.**
