# Syfe Bug Bounty Research Plan

**Status:** planning and reporting guidance only.  
**Program:** [hackerone.com/syfe_bbp](https://hackerone.com/syfe_bbp/)  
**Local policy snapshot:** `README.md` (last updated in-repo as 21 August 2025)  
**Local scope snapshot:** `scopes_for_syfe_bbp_at_2026-08-18_17_19_11_UTC.csv`

This document is a **legal, in-policy research plan** for finding and reporting security flaws to Syfe through HackerOne. It is **not** an attack runbook. It does not contain exploit payloads, attack procedures, or instructions for accessing anyone else’s data.

Before any live work, re-read the **live** HackerOne policy and scope. If this repo and HackerOne disagree, **HackerOne wins**.

---

## 1. Hard rules (non-negotiable)

These come from Syfe’s program, HackerOne disclosure rules, and safe-harbor conditions. Breaking them can void safe harbor, get you banned, and in the worst case become illegal.

### Always

1. Test **only in-scope assets** listed on HackerOne (mirrored in the CSV). Ask the program team **before** touching unscoped subdomains.
2. Interact **only with accounts you own** (or accounts the program gave you). Never use, guess, or reuse another person’s credentials, sessions, or tokens.
3. Prefer the **UAT bug-bounty environment** for discovery. Production is for **careful confirmation on your own account**, not for hunting at volume.
4. Identify production traffic with header `X-HackerOne-Research: <your HackerOne username>`.
5. If you sign up on production, use **only** an `@wearehackerone.com` address and the program’s signup URL.
6. Keep tests **non-destructive**: no data deletion, no fund theft, no service degradation, no support-queue flooding.
7. If you ever see **another user’s PII, financial data, or documents**, **stop immediately**, keep only the minimum evidence needed to show the issue exists, and **report**. Do not continue enumerating.
8. Submit **one issue per report** unless a chain is required to show impact.
9. Discuss findings **only** through HackerOne. Do not post write-ups, screenshots, or “almost vulns” on Discord, Twitter, or blogs without Syfe’s express consent — including resolved issues.

### Never

| Prohibited | Why |
| --- | --- |
| Social engineering of users or staff (phishing, vishing, smishing, pretexting) | Explicitly banned |
| DoS / DDoS, stress tests, resource exhaustion | Disqualifier; breaks availability |
| Brute force or automated attacks **on production** | Explicit disqualifier |
| Accessing or modifying **other people’s** accounts or data | Privacy violation; illegal |
| Pasting another account’s authorization token | Listed as non-qualifying **and** unsafe |
| Overwhelming support with messages | Disqualifier |
| Scanning third-party hosts (e.g. `help.syfe.com`) unless a finding clearly leads to a Syfe main-app issue | Out of scope |
| Public disclosure before Syfe has had time to fix (policy asks for **at least 90 days**) | Breaks safe harbor |
| Extortion or “pay me or I publish” | Breaks safe harbor |

### What this workspace will not do

This repository and any assistant working in it **must not**:

- send requests to Syfe production or UAT
- run scanners, fuzzers, or exploit code against Syfe
- download, reverse, or dynamically instrument Syfe apps in order to attack them
- build proof-of-concept exploit payloads

Live testing is **your** work, on **your** accounts, under **your** HackerOne identity, after you have claimed credentials through the official channel.

---

## 2. Goal and success criteria

**Goal:** produce a small number of **high-quality, reproducible, in-scope** HackerOne reports that Syfe can patch — not a large pile of scanner noise.

A report is worth submitting only if **all** of the following are true:

1. **In scope** on the current HackerOne asset list.
2. **Not** on the program’s non-qualifying / known-issue list (see §6).
3. Demonstrable on **accounts you own** (two self-owned accounts is the usual pattern for access-control issues).
4. If found on UAT first: **reproduced on production** against **your** production account. UAT-only findings are generally **not eligible**.
5. Impact is **real**: another researcher following your steps on *their own* test accounts would see unauthorized access, unauthorized state change, or a financial/integrity failure — not just a UI glitch.
6. You can write **detailed, numbered reproduction steps** without needing Syfe to guess.

Public reward language on Syfe’s site is “up to US$1,000” plus Hall of Fame. Treat third-party bounty tables as unofficial; confirm the live table on HackerOne.

---

## 3. Source-of-truth checklist

Do this **before** testing and again if you pause for more than a few days.

| Source | Use it for |
| --- | --- |
| [HackerOne program](https://hackerone.com/syfe_bbp/) | Policy, bounty table, credential claims, submissions |
| [Scope tab](https://hackerone.com/syfe_bbp/policy_scopes) | Canonical in-scope / out-of-scope assets |
| [Safe harbor](https://hackerone.com/syfe_bbp/safe_harbor) | Legal cover conditions |
| [Hacktivity](https://hackerone.com/syfe_bbp/hacktivity) | Duplicate / known patterns (login required) |
| [Syfe bug-bounty page](https://www.syfe.com/bug-bounty) | Extra exclusions; points to HackerOne as the official channel |
| This repo’s CSV | Offline snapshot of assets as of 18 Aug 2026 — **not** canonical |

**Credential rule from the program:** claim UAT credentials **on HackerOne**. New researchers may be unable to claim them. Syfe will **not** send credentials by email. Do not ask this assistant to retrieve or store program credentials.

---

## 4. In-scope map (from the 18 Aug 2026 snapshot)

Confirm each row on HackerOne before use. CIA columns are the program’s stated availability / confidentiality / integrity requirements.

| Asset | Role | Bounty | Notes for research |
| --- | --- | --- | --- |
| `uat-bugbounty.nonprod.syfe.com` | Primary **test** web app | Yes | Credentials valid **only** here. Findings must also apply on production to pay. Availability requirement is **low** (still: no DoS). |
| `api-uat-bugbounty.nonprod.syfe.com` | Test API | Yes | Same eligibility rule as UAT web. |
| `alfred-uat-31.nonprod.syfe.com` | Test **trading** API | Yes | Program provides a test APK **only** for dynamic testing of this endpoint. Claim test credentials on HackerOne. Static-analysis-only mobile findings are not enough; they must be shown on the **latest production build**. |
| `www.syfe.com` | Production web | Yes | Self-signup with `@wearehackerone.com` via the bug-bounty create-account URL. Availability requirement is **high** — be gentle. |
| `api.syfe.com` | Production user APIs | Yes | Identify with the research header. No automation / brute force. |
| `alfred.syfe.com` | Production trading APIs | Yes | High impact if authorization or order integrity fails. High availability — no load testing. |
| `mark8.syfe.com` | Market data API | Yes | Confidentiality requirement is **low**; integrity is **high**. Pure “I can read public-ish market data” is a weak report. Tampering with data others rely on is the interesting question — still only via your own session, no flooding. |
| Android `com.syfe` | Production Android app | Yes | Validate against the current Play Store build, not an old APK. |
| iOS app [Syfe Stay Invested](https://apps.apple.com/sg/app/syfe-stay-invested/id1497156434) | Production iOS app | Yes | Same: current App Store build. |

**Explicitly not a free-for-all:** `help.syfe.com` and other third-party sites are out of scope unless they **lead to** a vulnerability on a Syfe main app. Ask the program before expanding.

---

## 5. Environment strategy

```
                    claim H1 UAT creds
                            │
                            ▼
              ┌─────────────────────────┐
              │  UAT (nonprod)          │
              │  Discover & map         │
              │  Test on owned / issued │
              │  accounts only          │
              └───────────┬─────────────┘
                          │
                          │ if a real issue appears
                          ▼
              ┌─────────────────────────┐
              │  Production             │
              │  @wearehackerone.com    │
              │  X-HackerOne-Research   │
              │  Your account only      │
              │  Minimal, manual checks │
              └───────────┬─────────────┘
                          │
                          ▼
                    HackerOne report
                    (one issue, full steps)
```

### UAT (`*.nonprod.syfe.com`)

**Use for:** mapping the product, understanding APIs, checking whether an authorization or logic bug exists **on accounts you control**.

**Do not report as eligible if:**

- it is **information disclosure that exists only on UAT** (program lists this as non-qualifying)
- it is “I can open a debug view / log into any account on UAT” (explicitly non-qualifying)
- you cannot show the **same class of issue** on production

UAT availability is rated **low**, but “low” is not permission to knock it over. No floods, no brute force that could lock shared program accounts.

### Production

**Use for:** reproducing a UAT finding on **your** production user, or for issues that only exist in prod (signup, live KYC, live payments) using **your** identity.

**Constraints that matter in practice:**

- No automated scanning, fuzzing, or credential stuffing.
- No rate-limit / brute-force testing unless you already have a **clear, low-volume** demonstration of account takeover or financial harm — and even then, stay on **your** account and stop after the minimum proof. The program generally treats rate-limit issues as non-qualifying unless they are reproducible on production **and** abuse to ATO or financial damage.
- Do not complete real-money actions you cannot reverse just to “see what happens.” If a money-movement test is needed, use the **smallest** amount on **your** account and never send value to a third party.
- Add `X-HackerOne-Research` on requests you control (proxy / interceptor). If a native app cannot attach a custom header, note that in the report and keep the rest of the rules.

---

## 6. Noise filter (do not spend time here)

Skip these unless you have **additional impact** the program asks for. They are copied from the in-repo policy and Syfe’s public bug-bounty page.

### Program “non-qualifying / known”

- Third-party hosted sites (example given: `help.syfe.com`) without impact on the main app
- DoS
- Spamming / social engineering
- SSL/TLS “best practice” findings, missing SPF/DKIM/DMARC
- Bugs only in outdated browsers
- Rate-limit issues **unless** reproducible on production **and** tied to ATO or financial damage
- Information disclosure **on UAT**
- Vulnerable library with **no working demonstration of impact**
- Open redirect **unless** you can show extra security impact
- DOM XSS via `redirect-url` (program says a fix is already in progress; widespread)
- Promo-code URLs on web archives; promo-code enumeration
- Root / jailbreak detection bypass; SSL pinning bypass
- Credential leakage that is **informational because 2FA is in place**
- Self-XSS / file-upload XSS without a realistic victim
- Editing your **own** details on **non-KYC** accounts
- Response manipulation that **only** changes the UI
- CORS issues **unless** you can show data leaving the origin in a realistic way
- Debug views / logging into arbitrary UAT accounts
- Exposed API keys **without** a demonstration of what they actually allow **you** to do on **your** account
- Copy-pasting another account’s token (do not do this)

### Extra exclusions on syfe.com/bug-bounty

Treat as out of scope unless HackerOne says otherwise: network DoS, Hardenize/security-header scanner output, content injection, logout CSRF and other CSRF with no important state change, missing flags on non-sensitive cookies, UI/UX and typos, 401 injection, stack traces, host-header issues without impact, open ports without impact, banner grabbing, missing `X-Frame-Options` alone, cross-site tracing, CSP `unsafe-inline` without XSS, `robots.txt`, email spoofing, host-header open redirect, user enumeration.

### Mobile static analysis trap

The alfred-UAT asset text is explicit: exported components, manifest issues, insecure storage **patterns**, root detection, pinning, hardcoded secrets, and similar **must be validated on the latest production build**. A JADX screenshot is not a report.

---

## 7. Account setup (researcher-owned only)

You want **separation of identities**, all owned by you:

| Account | Purpose |
| --- | --- |
| HackerOne user | Reports, credential claims, policy |
| `@wearehackerone.com` mailbox | Production signup (required for bounty eligibility) |
| UAT account(s) issued by the program | Discovery |
| Production account A | “Victim” role — **your** prod user |
| Production account B (optional, also yours) | “Attacker” role for access-control checks between two **self-owned** users |

**Do not** share these accounts with anyone. **Do not** test against friends’ real investment accounts.

If the program will not issue UAT credentials, stay on production **only** with the wearehackerone identity, stay manual, and stay inside your own account. Do not try to “borrow” UAT by attacking it.

Production signup URL from the scope CSV:

`https://www.syfe.com/create-account?utm_source=bug_bounty&medium=bug_bounty`

---

## 8. How to think about Syfe (threat model, not a hit list)

Syfe is a **MAS-licensed** digital wealth manager and brokerage (Singapore CMS licence; Hong Kong entity exists separately). Public product surfaces that matter for security research:

- **Onboarding / KYC** — Singpass MyInfo or manual ID upload; investment knowledge and risk questionnaires
- **Managed portfolios** — Core, REIT+, thematic/custom, protected, etc.
- **Cash management** — Cash+ style products, deposits and withdrawals
- **Brokerage / Trade** — orders across markets, fractional shares, options (as offered), buying power
- **Funding rails** — PayNow, FAST, eGIRO, TT, and similar; name-matching to the account holder
- **Mobile apps** — same products, plus device-local session and storage
- **Market data** — `mark8` (integrity > confidentiality)

Syfe’s own security page highlights **OTP 2FA**, encryption in transit, and AWS (Singapore). The program therefore treats “I found a password in a JS file” as weak **if 2FA still stops account takeover**.

### What actually gets paid in a fintech program

Rank research time by **impact the program’s CIA ratings already hint at**:

1. **Broken object/function authorization** between two accounts **you own** (the second user can read or change the first user’s portfolios, documents, orders, bank details, or PII).
2. **Session / authentication failures that bypass 2FA** on an account you own (not “OTP is only 6 digits”).
3. **Integrity of money or orders** on your account: a request you are not supposed to be able to make actually moves cash, changes a beneficiary, or places/cancels/modifies an order.
4. **Cross-product confusion** — brokerage vs managed vs cash vs market-data tokens used in the wrong API.
5. **Mobile issues that work on the current store build** and affect session, local secrets that enable ATO, or IPC that exposes **your** data to another app in a realistic way — **not** pinning/root bypass.

Deprioritize: headers, TLS grading, open redirects with no follow-on, self-XSS, UAT debug noise, third-party help center, market-data “leaks” of information that is supposed to be widely available.

---

## 9. Research phases

Work in order. Do not skip the legal/setup phase.

### Phase 0 — Policy freeze

- [ ] Logged into HackerOne `syfe_bbp` and saved a dated copy of policy + scope
- [ ] Compared live scope to this repo’s CSV; noted drift
- [ ] Read hacktivity / known issues so you do not re-report `redirect-url` XSS or pinning
- [ ] Confirmed you can claim (or cannot claim) UAT credentials
- [ ] Created `@wearehackerone.com` alias and production account **if** you will touch prod
- [ ] Configured your interceptor to add `X-HackerOne-Research` on production
- [ ] Wrote down a **stop list**: other users, DoS, automation on prod, support spam

### Phase 1 — Product map (passive / your session only)

On UAT (preferred) or your prod account:

- List **features you can reach** while logged in as yourself: onboarding, profile, KYC upload, portfolios, funding, withdrawals, beneficiaries, documents/statements, referrals, support chat entry points, brokerage orders, watchlists, market data.
- Note **which host** each feature calls (`www` vs `api` vs `alfred` vs `mark8` vs UAT twins).
- Record **identifiers** the app uses for *your* objects (portfolio id, order id, document id, account id). You will only ever swap these between **accounts you own**.
- Ignore third-party pixels, analytics, and the help center unless they clearly invoke a Syfe API with your session.

Output: a personal surface map (keep it private; it may contain session-related detail). Do not commit secrets to this git repo.

### Phase 2 — Authorization research (highest expected value)

Question to answer, using **two accounts you own**:

> If I am logged in as B, can I read or change an object that belongs only to A?

Cover object types you actually have: profile, KYC file metadata, linked bank account, portfolio, cash balance, order, statement, device/session list, beneficiary.

**Rules for this phase:**

- Create the object on A, then try the **same type of request** as B using B’s own session. If it fails, that is a **pass**, not a finding.
- Never brute-force IDs on production. On UAT, still avoid noisy enumeration that could hit **other researchers’** program accounts. Prefer IDs you generated.
- If a response ever contains **someone else’s** name, NRIC, document, or holdings, stop and report.

### Phase 3 — Authentication and session (your accounts only)

High-level questions (no bypass recipes):

- Does a session from UAT work on production, or the reverse? If yes, can it affect **only your** accounts or is it a wider issue? Report with care; do not replay anyone else’s token.
- After password change or logout, is the old session dead on **web and app**?
- Can 2FA be skipped on a **state-changing** action (withdrawal, beneficiary add, password change) on **your** account?
- Cookie / token flags matter only if you can show a **realistic** theft path that is not “self-XSS” and not “I already have the victim’s token.”

Remember: credential dumps without a path past 2FA are informational.

### Phase 4 — Business logic and integrity (your money, tiny amounts)

Questions, not procedures:

- Can a **client-side-only** control (hidden field, disabled button, edited JSON) change an amount, instrument, or destination **on the server** for **your** account?
- Can you perform a step out of order (skip a disclosure, skip knowledge assessment) in a way that would matter to a regulated firm — and is it more than “non-KYC profile edit,” which is already out of scope?
- Race or double-submit on **your** withdrawal or order: if you try this, use a trivial amount, once or twice, never as a load test.
- Promo and referral: **enumeration of codes is out of scope**. Only look if there is extra impact (for example applying another user’s unique benefit without their involvement) on accounts you own.

### Phase 5 — Mobile (current store builds)

- Install from Play Store / App Store, not a random APK, for anything you will report against production.
- Use the program APK **only** as instructed: dynamic testing against `alfred-uat-31.nonprod.syfe.com` with **claimed** credentials.
- Look for issues that affect **your** data at rest, **your** session handling, or cross-app exposure on a non-rooted / non-jailbroken device. Pinning and root-detection bypass are **out**.
- Any static finding (secret, exported component, backup flag) is a **lead**. It becomes a report only after you show impact on the **latest production** app **without** violating the never-list.

### Phase 6 — Production confirmation

For each UAT candidate:

1. Recreate on **your** production account with the research header.
2. If it does not reproduce, **do not submit** as a bounty issue (you may still ask the program if they want a UAT-only note — they said those are not eligible).
3. Keep traffic minimal. One clean reproduction is better than a hundred retries.

### Phase 7 — Report

Use the template in §12. Submit through HackerOne only.

---

## 10. Hypothesis backlog (classes of questions)

These are **research questions**. They are not permission to run exploits, and they are not a step-by-step attack. For each, the only allowed demonstration is on **accounts you own**, with **minimum** data.

| ID | Area | Question | Likely eligibility notes |
| --- | --- | --- | --- |
| H1 | Object authorization | Can user B read A’s portfolio, orders, statements, or KYC metadata by swapping an id in a normal API call B is allowed to make for B’s own objects? | High value if yes on **production**. Stop if you hit a third person’s data. |
| H2 | Function authorization | Can a logged-in user invoke an admin, ops, or “other product” action the UI never shows, and does it change **their** (or worse, another owned account’s) state? | Must be a real capability, not a 403 JSON that the UI ignores. |
| H3 | Token confusion | Does a token minted for `mark8`, `alfred`, web, or UAT authorize a different API than intended **for your user**? | Show a concrete extra capability. |
| H4 | 2FA gap | Can a sensitive action complete with password/session only, contrary to what the UI claims, on **your** account? | Credential leak remaining behind 2FA is informational. |
| H5 | Session lifetime | Do logout, password reset, or device revoke actually kill app + web sessions for **you**? | Common duplicate; still valid if you show a live session surviving a revoke. |
| H6 | Beneficiary / payout integrity | Can you add or alter a payout destination, or move funds, by changing request fields the server should not trust — **to accounts/banks you own**? | Never redirect value to anyone else. Tiny amounts only. |
| H7 | Order integrity | Can you place, alter, or cancel **your** orders in ways the server should reject (price, instrument, account, after-hours, insufficient buying power)? | No market manipulation; no other users’ orders. |
| H8 | KYC / eligibility | Can you obtain a **verified** capability the program considers in-scope without completing verification? | “Edit own non-KYC profile” is **out**. Skip that. |
| H9 | File access | Can user B download A’s uploaded document if both accounts are yours? | If a file is not yours, stop. |
| H10 | CORS / postMessage | Can a **realistic** browser origin read **your** authenticated data? | CORS without a realistic read is out. |
| H11 | Mobile local storage | On a current production build, is there a realistic way another app or user of the same device obtains **your** session without root/jailbreak bypass as the “exploit”? | Pinning/root bypass out. |
| H12 | Market data integrity | Can **your** client make `mark8` return or cache values that could mislead **your** trading decisions in a server-trusted way? | Confidentiality is low; do not flood the API. |

Track each hypothesis in `research-log.md` as `open / rejected (out of scope or no impact) / confirmed on UAT / confirmed on prod / reported`.

---

## 11. Daily operating rhythm (when *you* test)

1. **Re-read** the never-list (5 minutes).
2. Pick **one** hypothesis and **one** asset.
3. Work only on **your** sessions. If a tool wants to spider the whole site, **do not** point it at production.
4. Write notes in the research log **as you go** (request id, timestamp, which of *your* accounts).
5. If blocked, **stop**. Ask Syfe on the HackerOne thread or report a question — do not “try harder” against production.
6. End of session: log out, do not leave interceptors pointed at prod, **do not** commit HAR files, tokens, or KYC images to git.

---

## 12. Report template (HackerOne)

Submit **one vulnerability per report**.

```text
Title:
[Asset] [vuln class] — [impact in one line]
Example: api.syfe.com — broken object authorization on statements — user B can read user A’s statement metadata (both accounts owned by reporter)

Assets:
- hostname / app version / build number
- environment: UAT and/or production (must include production for bounty)

Weakness:
- CWE / HackerOne weakness (e.g. improper access control)

Severity (your estimate):
- Impact, likelihood, and why this is not a UI-only issue

Summary:
- What is wrong, in plain language
- Who is affected (other users / only self / financial integrity)
- What an attacker with their own account could do — do not attach working exploit code

Prerequisites:
- Two self-owned accounts (A, B) or a single self-owned account
- App version / browser
- @wearehackerone.com production user if prod is involved

Reproduction steps:
1. Numbered, complete, starting from login on YOUR accounts
2. Exact URL/path and method (no payload pack, no third-party victim)
3. What you changed (e.g. object id belonging to account A, requested while authenticated as B)
4. Expected vs actual result
5. Proof that it also works on production (screenshots of YOUR data only)

Impact:
- Confidentiality / integrity / availability mapped to the asset’s ratings
- Why this is not on the non-qualifying list
- Any limit you observed (guessable ids vs UUIDs, 2FA still in the way, etc.)

Mitigation idea (optional, high level):
- e.g. “authorize object access from server-side session, not from client-supplied id alone”

Evidence:
- Redacted screenshots / response snippets showing ONLY your test accounts
- HAR optional; strip cookies and tokens before upload if you include one
```

**Do not** attach exploit scripts, mass-ID lists, or other customers’ data.

---

## 13. Decision tree

```
Found something interesting?
        │
        ├─ Other person’s data appeared?  → STOP. Minimize evidence. Report. Do not continue.
        ├─ Out of scope asset?            → Do not test further. Ask program if unsure.
        ├─ On the non-qualifying list?    → File only if you have the extra impact they asked for.
        ├─ UAT only, cannot show on prod? → Not eligible. Do not expect a bounty.
        ├─ Needs brute force / DoS?       → Do not. If you already have a single-request demo, report that.
        ├─ Two of your accounts show BAC? → Write the report. One issue per ticket.
        └─ Unsure                         → Ask the program on HackerOne, don’t expand the blast radius.
```

---

## 14. Collaboration rules for this repo

- Keep **policy and plan** here. Keep **secrets, HARs, cookies, KYC, and live notes** off git (use your private HackerOne draft or a local folder that is gitignored).
- Do not ask an assistant to “just quickly test” Syfe. That is out of policy for the program and for this workspace.
- If you want help later, safe asks look like: “is this class of issue in-scope?”, “help me phrase impact”, “review my report for policy violations”, “compare my notes to the non-qualifying list.”
- Unsafe asks look like: “write a PoC”, “give me a bypass”, “scan api.syfe.com”, “decode this JWT and use it.”

---

## 15. First-week suggested sequence (still no attacking)

A realistic, policy-aligned sequence **for you**, not for an unattended agent:

1. **Day 1:** Policy, scope, hacktivity, credential claim, wearehackerone signup, interceptor header, two self-owned accounts if possible.
2. **Day 2:** Logged-in map of UAT (or prod if no UAT). Inventory of *your* object IDs per host. No scanners on production.
3. **Days 3–4:** Hypothesis H1–H2 only (authorization) between your accounts. Highest chance of a real, payable bug in a wealth app.
4. **Day 5:** Session / 2FA questions on your account (H4–H5).
5. **Later:** Logic on tiny self-transfers (H6–H7), then mobile current-build checks, then mark8 integrity — only if authorization work is exhausted.

If UAT credentials are unavailable, compress to production self-signup and **authorization + session** only, at very low request volume.

---

## 16. Quick reference: production request identity

From the program:

- Header: `X-HackerOne-Research: <HackerOne username>`
- Signup email: `@wearehackerone.com` only
- Signup URL (from scope notes): `https://www.syfe.com/create-account?utm_source=bug_bounty&medium=bug_bounty`

If you cannot attach the header (some mobile paths), say so in the report and keep every other rule.

---

*This plan does not authorize testing beyond Syfe’s HackerOne policy. When in doubt, do not send the request — ask the program.*
