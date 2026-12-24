# Security Policy

The **Scam Message Checker** from PwnThePrompt runs entirely in the browser. Its core
promise — *your message never leaves the page* — is a security property, and reports
that challenge it are especially welcome.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.** Instead:

1. **Preferred:** use GitHub's private vulnerability reporting — the **"Report a
   vulnerability"** button on this repo's **Security** tab.
2. **Backup:** DM **[@PwnThePrompt](https://x.com/pwntheprompt)** on X.

I aim to acknowledge reports within **5 business days** and will agree a fix and
disclosure timeline with you. Reporters are credited if they wish.

## What's in scope (especially valuable)

- **Any network request the page makes.** The tool is designed to make *zero* outbound
  requests — no scripts, fonts, analytics, or fetches. Any request that fires (so the
  pasted message or metadata could leave the browser) is a serious bug.
- **XSS / HTML injection** via the pasted message, the example text, or rendered output.
- **Any storage or exfiltration** of the user's entered text (localStorage, cookies,
  URL params, etc.) — the tool should retain nothing.
- Content-Security issues that would let a hosted copy load third-party code.

## Out of scope

- The heuristic engine's verdict accuracy (false positives/negatives). It's a
  slow-down-and-verify aid, not a guarantee — missed or over-flagged scams are a quality
  matter, not a security vulnerability. Improvement ideas are still welcome via a normal
  issue or PR.
- Attacks that require a maliciously modified, self-hosted copy.

## Supported versions

Only the latest commit on `main` / the live GitHub Pages build is supported.

## Safe harbor

Good-faith research that respects this policy is welcome. Don't attempt to attack other
users; test against your own copy of the page.
