# Scam Message Checker — README

A free, single-file, client-side tool that gives everyday people a fast, plain-English
read on a suspicious text, email, or DM. **No account, no install, no network calls** —
the message never leaves the browser. Part of PwnThePrompt's consumer traction lane,
alongside the open-source [`ptp-gateway-scan`](https://github.com/pwntheprompt/ptp-gateway-scan).

## Why it exists

AI-written scams have erased the old "bad grammar" tell, and every mainstream checker
(Scamio, Genie, Trend Micro, McAfee, Malwarebytes) wants an account, an app, or an AV
subscription. This tool's whole pitch is the opposite: **paste → verdict in seconds,
nothing to sign up for, and your text provably stays on your device.**

## How the engine works (v1 — heuristics)

Everything runs in vanilla JS in the browser. No frameworks, no data leaves the page.

1. **Signal detectors.** A set of weighted pattern-matchers, each covering one scam
   tactic: urgency/secrecy pressure, threats, government/agency impersonation (IRS, SSA,
   **DMV, and toll services like E-ZPass/SunPass**), bank/payment-provider and delivery
   impersonation, untraceable-payment demands (gift card / wire / crypto) **and surprise
   "fees,"** credential-and-code harvesting, too-good-to-be-true offers, and "move
   off-channel" requests. **v1.1 adds four high-value tactics:** vendor/invoice
   **bank-change (BEC)**, **job / fake-check scams**, and **investment-"mentor" /
   pig-butchering**.
   - **Family-emergency, tuned (v1.1).** Split into two signals: a *soft* "it's me / I
     lost my phone / new number" framing (low weight — won't reach Suspicious on its own)
     and a *strong* money-or-secrecy payload ("send money," "post bail," "don't tell
     Mom"). Framing escalates only when money, secrecy, or an off-channel push is also
     present — so "Mom is in the hospital, please come" no longer false-flags.
2. **Link analysis.** URLs are parsed and scored for shorteners, raw-IP hosts,
   brand-lookalike domains (e.g. a "chase" link whose real domain isn't `chase.com`),
   scam-favored TLDs (`.top`, `.live`, …), `http://` insecurity, and punycode disguises.
   A link to a genuine official domain adds little or nothing.
3. **Weighting + combinations.** Signal weights are summed, and a few high-confidence
   **combinations** escalate straight to "Likely Scam" — e.g. *payment demand +
   urgency/impersonation*, or *family emergency + payment*. This catches the patterns
   that matter even when the raw score is moderate.
4. **Tiered verdict.** The score and combinations map to one of three tiers (below).

### Verdicts are tiered — never "safe"

| Tier | Meaning |
| --- | --- |
| **Likely Scam** | Strong scam signals or a known high-confidence combination. |
| **Suspicious — Verify Separately** | Some red flags; treat with caution and confirm through a trusted channel. |
| **No Obvious Red Flags Found (Still Verify Independently)** | Didn't trip the common patterns. **This is not "safe" or "legitimate."** |

The tool **never** outputs "safe," "legitimate," or "guaranteed." Every verdict carries
the disclaimer: *"Automated analysis for informational purposes only. Not legal,
financial, or security advice."*

### Output

Each verdict shows **Red Flags Found** (with the exact phrase matched), **Why It's
Suspicious**, and **Do This Next** — tailored steps plus always-on guidance: don't click
links or call numbers in the message, contact the organization through a number you look
up yourself, and for any emergency claim, hang up and call the person directly using a
**pre-agreed family safe phrase**.

### Built-in examples + self-test

Built-in example messages let users see it work: bank, delivery, family emergency,
government, crypto giveaway, **vendor bank-change (BEC), remote-job/fake-check,
trading-mentor, and unpaid-toll** — plus two that should **not** flag (a legitimate
appointment reminder and a benign "it's me" text). A self-test panel runs them all
through the engine and shows **expected vs actual** tier, so accuracy is inspectable.
Current result: **11/11 match expected tiers.** The legitimate reminder and the benign
"it's me" both score low (no over-flagging), and separate guard checks — a real
`amazon.com` link, a normal vendor note, and "Mom is in the hospital, please come" —
all stay low.

## Limits — read before trusting it

This is a **keyword/heuristic** engine. It is a prompt to slow down and verify, not a
verdict to rely on. Known limits (honest, and unchanged in spirit by v1.1 — more
coverage does not make it comprehensive):

- **English-language patterns only.** Other languages largely pass through.
- **Novel or reworded scams** that avoid classic keywords can score low. The new BEC,
  job, pig-butchering, and toll detectors match common *phrasings* — a scammer who
  rewords (e.g. "our remittance info is different now" instead of "bank details
  changed") can slip past. Treat any payment or bank-change request with independent
  verification regardless of what this tool says.
- **No live link inspection.** It judges a URL's *shape* (shortener, raw IP, brand/agency
  lookalike, scam TLD), not where it actually leads or the domain's reputation — a
  client-side tool can't fetch the destination. Toll/DMV detection assumes legitimate
  agencies live on `.gov`; a few real toll operators use `.com`, so a genuine notice
  could be flagged (safe-side error) and a lookalike on an unusual TLD could still slip.
- **Image/screenshot scams, QR codes, and attachments** aren't read (text only).
- **It can over-flag** a legitimate but genuinely urgent message, or a real invoice that
  happens to mention a bank detail. That's the safe side of the error — but worth knowing.
- **BEC detection is a prompt, not proof.** It cannot confirm whether a bank-change is
  real; it only tells the user to verify by voice. The actual defense is the phone call.

## ⚠️ What could create false reassurance (and how this build guards against it)

- **"No red flags" reading as "safe."** Guard: that tier is explicitly labeled *"Still
  Verify Independently,"* says in plain text it is **not** a guarantee, and the word
  "safe" appears nowhere in any verdict.
- **A clean score on a polished AI scam.** Guard: the always-on "Do This Next" steps and
  the disclaimer appear on **every** verdict, including the low tier — so even a message
  that scores zero still tells the user to verify through a trusted channel.
- **Trusting the link check too much.** Guard: link analysis is described as shape-only;
  the tool never says a link is safe, only flags ones that look disguised.
- **Over-trust from the self-test "6/6."** Guard: the panel states it's a sanity check on
  hand-written examples, "not proof of real-world accuracy."

## What an LLM layer would add later (NOT built yet)

A future v2 could add an optional LLM pass for:
- **Context and intent** beyond keywords — catching scams that use no classic trigger
  words, sarcasm, or unusual phrasing.
- **Multilingual** understanding.
- **Explanations in the user's own words** and tailored, situation-specific advice.
- **Novel-pattern detection** as scam scripts evolve.

**The tradeoff — and why it's deliberately deferred:** sending text to a server-side LLM
**breaks the core privacy promise** (text would leave the device). Any LLM layer must be
either (a) an on-device/local model, or (b) strictly opt-in with an explicit, separate
consent that the default, private, client-side check never requires. Until that's solved
cleanly, v1 ships client-side-only so the "your message never leaves this page" claim
stays provably true.

## Deploy

It's one file. Host `index.html` anywhere static (GitHub Pages, Netlify, an S3 bucket,
your own site). No build step, no backend, no environment variables. To keep the privacy
claim honest, **don't add analytics, fonts, or any external script** — it currently makes
zero network requests by design.

**v1.1 is public-ready:** the `noindex` tag was removed so search engines can find it,
and the Claude-artifact search tag was dropped (not needed on your own host). Add a
normal `<meta name="description">` / Open Graph tags for sharing if you like — they don't
make network calls.

---
*Free tool from PwnThePrompt — "I break AI before attackers do."*
