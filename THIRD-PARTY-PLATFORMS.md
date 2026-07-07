# Third-Party Platforms

Markus interacts with external websites and services **using your accounts**. **We are not affiliated with, endorsed by, or responsible for these platforms.**

**YOU MUST READ AND COMPLY WITH EACH PLATFORM'S TERMS OF SERVICE.**

This document highlights risks — it is **not** a complete summary of third-party rules.

---

## 1. General warning

Most social and email platforms:

- **Prohibit or restrict automation** in some or all cases
- **Change their UI and policies** without notice (breaking automation)
- **May suspend or ban accounts** suspected of bot-like behavior
- **Do not care** that you used a "local-first" or "AI assistant" tool

**Markus may work today and get your account restricted tomorrow. That risk is yours.**

---

## 2. Platforms Markus may automate (v1)

| Platform | Typical use in Markus | Risk notes |
|----------|----------------------|------------|
| **X (Twitter)** | Posting Agent | Strict automation rules; API vs browser automation policies differ; account locks common |
| **Reddit** | Posting, Engagement, Promoter | Subreddit rules vary; self-promotion often banned; sitewide rules against spam and manipulation |
| **Medium** | Posting Agent | Partner program rules; quality and promotion guidelines |
| **Substack** | Posting Agent | Publisher terms; email list consent for newsletters |
| **Quora** | Engagement (primary), Promoter | Answers must be genuine; promotional content restricted; automation may violate ToS |
| **Email (SMTP)** | Outreach Agent | CAN-SPAM, CASL, GDPR; provider acceptable-use policies |

Always read the **current** official terms on each platform's website.

---

## 3. Authentication

Markus may sign in via:

- **Native username/password** (e.g. Reddit)
- **Google OAuth** (e.g. Medium, X, Substack when configured)

Google and each platform have their own authentication and security policies. **Use app passwords where recommended.** Automated login may trigger CAPTCHA or security challenges we cannot solve.

**You are responsible for credential security.** See [Data & Security](./DATA-AND-SECURITY.md).

---

## 4. Ollama (local LLM)

Ollama runs **on your machine**. Its models and licenses are subject to Ollama and model publisher terms. Generated content is **your** responsibility.

---

## 5. Pexels (optional images)

If you configure a Pexels API key, requests go to Pexels from **your** network using **your** key. You must comply with the [Pexels license](https://www.pexels.com/license/) including attribution when required.

---

## 6. Microsoft Store / Windows (future distribution)

If distributed via Microsoft Store, additional Microsoft platform policies apply to the packaging and billing layer. Software behavior remains local-first unless documented otherwise.

---

## 7. No developer API use

Markus v1 is designed around **browser automation**, not official platform developer APIs. Platforms may treat this differently from approved API clients — often **less favorably**.

**Do not assume that because Markus runs locally, platforms permit your use.**

---

## 8. Account restrictions and disputes

If a platform restricts your account:

- **Contact that platform's support** — we cannot restore your account
- **Do not** continue automating aggressively against their warnings
- Review what Markus agents did and adjust cadence and content

We disclaim all liability for platform enforcement actions. See [Disclaimer](./DISCLAIMER.md).

---

## 9. Your checklist before enabling a platform

- [ ] I have read the platform's current Terms of Service and community rules
- [ ] I understand automation may violate those terms
- [ ] I accept possible account suspension or ban
- [ ] I will review AI-generated content before publishing
- [ ] I will respect rate limits and community norms
- [ ] I use accounts and credentials I am authorized to use
- [ ] I have secured my local machine and credential storage

**If you cannot check all boxes, do not connect that platform to Markus.**

---

Official platform terms (verify current URLs yourself):

- X: [https://x.com/en/tos](https://x.com/en/tos)
- Reddit: [https://www.reddit.com/policies/user-agreement](https://www.reddit.com/policies/user-agreement)
- Medium: [https://policy.medium.com/medium-terms-of-service-9db0094a1e0f](https://policy.medium.com/medium-terms-of-service-9db0094a1e0f)
- Substack: [https://substack.com/tos](https://substack.com/tos)
- Quora: [https://www.quora.com/about/tos](https://www.quora.com/about/tos)
- Google: [https://policies.google.com/terms](https://policies.google.com/terms)
