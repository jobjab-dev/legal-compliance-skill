# AGENTS.md — Global Legal & Privacy Compliance Instructions

This repository uses the **Global Legal Compliance** engineering standard to audit codebases and enforce technical privacy controls across **GDPR (EU/UK)**, **CCPA/CPRA & US State Privacy Laws**, **LGPD (Brazil)**, **PIPEDA / Quebec Law 25 (Canada)**, **APAC Privacy Laws (PDPA, APPI, DPDP Act, Privacy Act)**, **COPPA**, and **Apple App Store / Google Play Store** requirements.

## 5 Non-Negotiable Technical Guardrails

1. **Zero Pre-Consent Tracking**: Block all non-essential analytics, ad pixels, and session replay SDKs (GA4, Meta Pixel, TikTok Pixel, PostHog, Mixpanel, Hotjar, Sentry Replay) until explicit user opt-in. Automatically honor Global Privacy Control (`navigator.globalPrivacyControl` / `Sec-GPC: 1`). Allow only strictly necessary cookies prior to consent.
2. **Granular & Unbundled Consent (Cookies + Signup Clickwrap)**: Layer 1 cookie banners must present **Accept All** and **Reject All** with equal visual prominence, keep optional categories (`analytics`, `marketing`, `preferences`) defaulted to `OFF`, and expose a persistent withdrawal control. Signup forms must use an unchecked-by-default clickwrap checkbox for Terms & Privacy (recording `terms_version`, `privacy_version`, and UTC timestamp server-side) and keep optional marketing/AI-training consents strictly separate and unchecked.
3. **Full Account & Data Deletion Flow**: Provide self-service **in-app deletion** (Apple Guideline 5.1.1(v)) and a **public web deletion URL** (Google Play). Cascade deletion across DB tables, Auth providers, object storage, caches, and third-party processors (e.g., Stripe, Adyen); revoke Sign in with Apple / OAuth tokens; decouple mandatory accounting records using `ON DELETE SET NULL` with zero PII.
4. **Verifiable Consent Logging**: Persist every consent grant/change/withdrawal in an append-only audit log (`consent_id`, `user_id`/`anonymous_id`, UTC `recorded_at`, `policy_version`, `categories`, `method`, `gpc_signal`, keyed-HMAC IP hash). Support JSON DSAR export within statutory timelines (15 days LGPD, 30 days GDPR/APAC/PIPEDA, 45 days CCPA).
5. **PII Data Minimization, Purpose Limitation & Safe Logging**: Minimize collected PII, enforce purpose limitation (never repurpose user data for marketing blasts, ad uploads, or AI model training without checking an explicit server-persisted opt-in flag), protect sensitive categories (government-issued IDs, biometrics, health, religion/ethnicity, precise geolocation), redact PII/tokens/PANs/national IDs from logs and error trackers, and enforce neutral age-gating / Verifiable Parental Consent where minors may access the app.

## Solo / Indie Dev Mode (Pre-Launch / Unincorporated)

- When the project has no registered company yet, require ONLY project/developer name, contact email, and country/jurisdiction. Never demand or flag missing business registration, personal home address, a formal DPO (GDPR Art. 37 applies only at large scale / special-category scale), EU/UK Representative, or SEO social links (`sameAs`).

## 4-Step Audit Workflow

1. **Scan**: Inspect manifests (`package.json`, `.env.example`, mobile manifests `Info.plist`, `PrivacyInfo.xcprivacy`, `AndroidManifest.xml`), templates/layouts, tracking scripts, cookie banners, signup clickwrap forms, secondary-use pipelines (marketing/CRM/AI training), deletion flows/SQL schemas, loggers, and legal routes (`/privacy`, `/terms`, `/cookies`, `/delete-account`).
2. **Flag**: Cite exact `file:line`, violated guardrail, applicable regulation(s), and observed evidence.
3. **Prioritize**:
   - `HIGH` (Launch Blocker): Pre-consent tracking, bundled/pre-checked marketing or AI-training consent, unauthorized secondary data use without opt-in, missing in-app or web account deletion, missing Apple OAuth revocation, raw PII/secrets in logs, missing ATT/`PrivacyInfo.xcprivacy`, unconsented child data.
   - `MEDIUM` (Compliance Gap): Unequal cookie buttons, missing versioned Terms clickwrap record, missing consent ledger, missing GPC support, missing DSAR export, incomplete sub-processor disclosures.
   - `LOW` (Hardening): Missing cookie security flags, missing log/data retention TTL jobs, stale policy timestamps.
4. **Patch**: Remediate `HIGH` issues first with minimal, verified fixes, then re-scan modified files.

## Progressive Reference Loading

When `skills/legal-compliance/` is present in the project, load supplementary files only as needed:
- `skills/legal-compliance/SKILL.md` — Core skill definition.
- `skills/legal-compliance/references/regulations-matrix.md` — Global jurisdiction matrix (EU/UK GDPR, US CCPA/CPRA & state laws, LGPD, Canada, APAC), COPPA/AADC, Apple/Google store checklists.
- `skills/legal-compliance/references/technical-patterns.md` — Consent gates, equal-weight banner, HMAC consent ledger, cascade deletion, Pino PII redactor, DSAR export.
- `skills/legal-compliance/references/legal-templates.md` — Sub-processor auto-detection map and `[PLACEHOLDER]` templates for Privacy Policy, Terms of Service, and Cookie Policy.

> **Legal Disclaimer**: These rules assist with technical privacy engineering best practices and do not constitute formal legal advice.
