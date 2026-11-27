# Legal Compliance Skill (`legal-compliance`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-Standard-emerald.svg)](skills/legal-compliance/SKILL.md)
[![Regulations](https://img.shields.io/badge/Global-GDPR_%7C_CCPA%2FCPRA_%7C_LGPD_%7C_APAC_%7C_COPPA-indigo.svg)](skills/legal-compliance/references/regulations-matrix.md)
[![Mobile Stores](https://img.shields.io/badge/Stores-Apple_App_Store_%7C_Google_Play-slate.svg)](skills/legal-compliance/references/regulations-matrix.md)
[![Works With](https://img.shields.io/badge/Works_With-Claude_Code_%7C_Cursor_%7C_Windsurf_%7C_Antigravity_%7C_Copilot_%7C_Codex_%7C_Cline_%7C_Roo-black.svg)](#quick-install)

A universal, production-ready AI Agent Skill and cross-IDE rule pack ([`jobjab-dev/legal-compliance-skill`](https://github.com/jobjab-dev/legal-compliance-skill)) that turns your AI coding assistant into a **Senior Privacy Engineer**. It audits web and mobile codebases against global privacy frameworks, flags compliance gaps by severity, and patches consent gates, account deletion flows, log redaction, and legal disclosures.

---

## Covered Regulations & Store Mandates

| Framework / Region | Key Technical Controls Enforced |
|---|---|
| **GDPR** (EU/EEA & UK) | Zero pre-consent tracking, equal-weight Accept/Reject cookie UX, Art. 17 erasure, Art. 20 JSON export, consent audit logs, 72h breach readiness |
| **CCPA / CPRA & US State Laws** | Mandatory **Global Privacy Control** (`navigator.globalPrivacyControl` & `Sec-GPC: 1`) enforcement, "Your Privacy Choices" opt-out gates, 45-day DSAR support |
| **LGPD** (Brazil) | Explicit lawful bases, automated **15-day** DSAR export readiness, DPO contact disclosure, cross-border transfer notices |
| **Canada** (PIPEDA & Quebec Law 25) | Privacy-by-default (`OFF` tracking/profiling), meaningful consent, Privacy Officer disclosure, cross-border transparency |
| **APAC** (PDPA, APPI, DPDP Act, Privacy Act) | Opt-in / clear notice & purpose limitation, overseas transfer disclosures, government ID & sensitive data minimization |
| **COPPA & Youth Privacy** | Neutral age-gating, Verifiable Parental Consent (VPC) triggers for under-13 users, zero persistent ad/tracking identifiers without VPC |
| **Apple App Store & Google Play** | In-app account deletion (Apple 5.1.1(v)), public web deletion URL (Google Play), **Sign in with Apple** `/auth/revoke` token revocation, ATT (`NSUserTrackingUsageDescription`), `PrivacyInfo.xcprivacy`, Data Safety alignment |

---

## Core Technical Guardrails & 4-Step Audit Workflow

Every installed adapter enforces 5 non-negotiable engineering guardrails:

1. **Zero Pre-Consent Tracking** — Blocks GA4, Meta Pixel, TikTok Pixel, PostHog, Mixpanel, Hotjar, and Sentry Replay until explicit opt-in, while honoring `Sec-GPC: 1` / `navigator.globalPrivacyControl`.
2. **Granular & Unbundled Consent (Cookies + Signup Clickwrap)** — Equal visual prominence for **Accept All** and **Reject All** on Layer 1, optional toggles defaulted `OFF`, persistent withdrawal, plus unchecked-by-default signup clickwrap recording `terms_version`/`privacy_version` separately from optional marketing/AI-training checkboxes.
3. **Full Account & Data Deletion** — Self-service in-app + web deletion cascading across DB (`ON DELETE CASCADE`), Auth, object storage, and third-party processors (Stripe, Adyen, Apple OAuth revocation), while decoupling anonymized tax invoices (`ON DELETE SET NULL`).
4. **Verifiable Consent Logging** — Append-only server ledger with UTC timestamps, policy version, categories, method, GPC status, and keyed-HMAC IP hashing.
5. **PII Data Minimization, Purpose Limitation & Safe Logging** — Blocks unauthorized secondary data use (marketing blasts, ad audiences, AI model training without explicit opt-in) and redacts emails, API keys, tokens, payment cards, SSNs/tax IDs, and government-issued IDs from logs and error trackers.

**Audit Workflow:** `1. Scan` -> `2. Flag (file:line + regulation)` -> `3. Prioritize (HIGH / MEDIUM / LOW)` -> `4. Patch`

> **Built for Indie / Solo Devs & Startups Too:** No registered company, home address, or DPO? In **Indie / Pre-Launch Mode**, the skill only asks for your project/developer name, contact email, and jurisdiction—never nagging you for corporate filings, personal home addresses, or an unnecessary DPO.

---

## Quick Install

### 1. Universal CLI (`npx skills`)

```bash
npx skills add jobjab-dev/legal-compliance-skill
```

### 2. Claude Code & Antigravity

Clone or run the included installer from your project root:

```bash
# macOS / Linux
./install.sh --claude
./install.sh --antigravity
```

```powershell
# Windows PowerShell
.\install.ps1 --claude
.\install.ps1 --antigravity
```

Or install manually by copying [`skills/legal-compliance/`](skills/legal-compliance/) into:
- **Claude Code:** `.claude/skills/legal-compliance/`
- **Antigravity / Codex:** `.agents/skills/legal-compliance/` (and [`AGENTS.md`](AGENTS.md) at repo root)

### 3. Cursor (`.cursor/rules/`)

```bash
# macOS / Linux
./install.sh --cursor

# Windows PowerShell
.\install.ps1 --cursor
```

Or copy [`adapters/cursor/legal-compliance.mdc`](adapters/cursor/legal-compliance.mdc) to `.cursor/rules/legal-compliance.mdc`.

### 4. Windsurf, GitHub Copilot, Codex, Cline, Roo Code & Manual

```bash
# Install everything into your current project
./install.sh --all

# Or target specific tools
./install.sh --windsurf --copilot --cline --roo
```

```powershell
# Windows PowerShell (install all)
.\install.ps1 --all

# Or target specific tools
.\install.ps1 --windsurf --copilot --cline --roo
```

Remote one-liner:

```bash
curl -fsSL https://raw.githubusercontent.com/jobjab-dev/legal-compliance-skill/main/install.sh | bash -s -- --all
```

#### Target Path Reference

| Agent / IDE | Installed Destination | Source File |
|---|---|---|
| **Claude Code** | `.claude/skills/legal-compliance/` | `skills/legal-compliance/` |
| **Antigravity / Codex** | `.agents/skills/legal-compliance/` + `AGENTS.md` | `skills/legal-compliance/` + `AGENTS.md` |
| **Cursor** | `.cursor/rules/legal-compliance.mdc` | `adapters/cursor/legal-compliance.mdc` |
| **Windsurf** | `.windsurf/rules/legal-compliance.md` | `AGENTS.md` |
| **GitHub Copilot** | `.github/copilot-instructions.md` | `adapters/copilot/copilot-instructions.md` |
| **Cline** | `.clinerules/legal-compliance.md` | `AGENTS.md` |
| **Roo Code** | `.roo/rules/legal-compliance.md` | `AGENTS.md` |

> **Safe Merge Behavior:** For `AGENTS.md` and `.github/copilot-instructions.md`, the installer wraps rules in `<!-- legal-compliance-skill:start/end -->` markers so re-running updates the rules without erasing your project's existing instructions.

---

## Example Prompts

### Full Pre-Launch Compliance Audit
> "Using the `legal-compliance` skill, run a full pre-launch global privacy and legal compliance audit across this codebase for GDPR, CCPA/CPRA, LGPD, PIPEDA/Law 25, APAC privacy laws, COPPA, and Apple App Store / Google Play requirements. Report findings by `HIGH` / `MEDIUM` / `LOW` severity with exact `file:line` references."

### Fix Pre-Consent Tracking & Cookie Banner
> "Audit our frontend analytics (`gtag`, `fbq`, PostHog) and cookie banner. Block all non-essential tracking until explicit opt-in, honor Global Privacy Control (`Sec-GPC` / `navigator.globalPrivacyControl`), and add an equal-weight Reject All button."

### Implement Cascade Account Deletion
> "Implement a full account deletion flow compliant with Apple Guideline 5.1.1(v) and Google Play's web deletion rule. Cascade delete user data across Postgres, object storage, and Stripe, revoke Sign in with Apple tokens, and keep anonymized invoices via `ON DELETE SET NULL`."

### Generate Tailored Privacy, Terms & Cookie Pages
> "Scan `package.json` and `.env.example` to detect all third-party sub-processors, then generate tailored Privacy Policy, Terms of Service, and Cookie Policy markdown pages using `skills/legal-compliance/references/legal-templates.md`."

---

## Repository Structure

```text
.
├── AGENTS.md
├── LICENSE
├── README.md
├── install.ps1
├── install.sh
├── .gitignore
├── adapters/
│   ├── copilot/
│   │   └── copilot-instructions.md
│   └── cursor/
│       └── legal-compliance.mdc
└── skills/
    └── legal-compliance/
        ├── SKILL.md
        └── references/
            ├── legal-templates.md
            ├── regulations-matrix.md
            └── technical-patterns.md
```

---

## Legal Disclaimer

**This repository provides technical engineering guardrails, code patterns, and starter documentation templates to assist developers in building privacy-respecting software. It does NOT constitute formal legal advice, create an attorney-client relationship, or guarantee regulatory compliance.** Privacy laws and app store policies vary by jurisdiction, business model, and data flows—always have your implementation and published legal policies reviewed by qualified legal counsel before launch.

## License

MIT License — see [LICENSE](LICENSE).
