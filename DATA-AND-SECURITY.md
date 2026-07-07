# Data & Security

**Markus is local-first. You own your data. You secure your data.**

This document describes where Markus stores information and **your** responsibilities. It is not a guarantee of security.

---

## 1. Local storage model

Markus is designed so that **operational marketing data stays on your Windows PC**:

```
Your PC
├── Markus app (Tauri + React UI)
├── Python sidecar (FastAPI)
├── SQLite database          ← products, agents, ledgers, settings
├── Chrome/Edge profiles     ← platform login sessions (automation)
├── media/                   ← images, GIFs per product
├── data/profiles/           ← isolated browser profiles per agent/platform
└── .env (dev) / keyring     ← credentials
```

**We do not operate a central cloud database** of your posts, drafts, or credentials in the standard product architecture.

---

## 2. What is stored locally

### Application data (SQLite)

May include:

- Product names and marketing context you enter
- Agent cadence instructions and configuration (JSON)
- Ledger entries (URLs, topics, status, timestamps)
- Research findings and handoff queue entries
- License state and compute profile metadata

**Location:** Typically under the app's `data/` directory (exact path depends on install mode).

### Browser automation profiles

Chrome user-data directories store cookies, local storage, and session tokens for platforms you log into (Medium, Reddit, X, etc.).

**Anyone with access to your PC and these folders may be able to access your logged-in sessions.**

### Credentials

| Method | Where | Notes |
|--------|-------|-------|
| **Production target** | Windows Credential Locker via `keyring` | Preferred for shipped builds |
| **Development** | `.env` at repo/install root | **Never commit to git. Never share.** |
| **Google / platform passwords** | `.env` or keyring | **Your** responsibility to rotate if exposed |

Markus reads credentials **locally** to drive automation. They are **not** sent to Markus developers by default.

### AI (Ollama)

Prompts and model outputs are processed on **localhost** (`127.0.0.1:11434`) unless you reconfigure Ollama. Model weights are downloaded to **your** machine.

### Logs

Console and terminal output may include URLs, error messages, or topic titles. Treat logs as sensitive if they reveal strategy or credentials.

---

## 3. Your security responsibilities

**YOU ARE RESPONSIBLE FOR:**

1. **Physical and OS security** — passwords, BitLocker/device encryption, screen lock
2. **Credential hygiene** — strong unique passwords, app passwords for Google/SMTP, rotation after leaks
3. **`.env` safety** — never commit, never paste in public chats, never screenshot with secrets visible
4. **Backups** — SQLite DB, profiles, and media if you care about recovery
5. **Secure deletion** — uninstalling Markus may leave data on disk; wipe folders if selling or disposing of hardware
6. **Malware** — compromised PC = compromised Markus data and platform sessions
7. **Network** — untrusted networks when automation browsers are active
8. **Who uses your PC** — family, employees, or attackers with local access

**We cannot recover your local database or credentials if you lose them.**

---

## 4. What we do not do (local-first v1)

- Store your platform passwords on our servers
- Host your posting history in our cloud
- Remotely wipe your local data (unless you install a future remote-management feature — would be disclosed separately)
- Guarantee encryption at rest for SQLite (unless you enable OS-level disk encryption)

---

## 5. Backups and data loss

Markus may corrupt or delete local data due to bugs, crashes, disk failure, or user error.

**Back up regularly** if ledgers and configuration matter to you.

We are **not liable** for lost local data. See [Disclaimer](./DISCLAIMER.md).

---

## 6. Personal data and compliance

If you store email addresses, names, or other personal data in ledgers or outreach lists, **you** may be a data controller under GDPR, CCPA, or similar laws.

Markus provides tools; **you** must:

- Have lawful basis for processing
- Honor opt-out and deletion requests from **your** contacts
- Maintain records required by your jurisdiction

We do not provide compliance consulting.

---

## 7. Incident response

If **your** credentials leak:

1. Rotate passwords immediately on affected platforms
2. Revoke app passwords and active sessions
3. Delete or regenerate Chrome profile folders used by Markus
4. Remove secrets from `.env` and regenerate keys

If you believe Markus has a **security vulnerability**, report it via the primary Markus repository (do not publish exploit details publicly before a fix window if responsible disclosure is requested).

---

## 8. Future network features

License validation, update checks, or optional crash reporting may add **limited** network communication in future versions. We will document exactly what is transmitted before enabling such features.

Until then, assume **everything sensitive stays local — and stays your problem to protect.**

---

**Use Markus only on devices and accounts you control and secure.**
