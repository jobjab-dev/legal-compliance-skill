---
name: legal-compliance
description: Use when auditing a codebase for global web or mobile privacy compliance, reviewing pre-launch legal readiness, implementing analytics, cookie banners, consent logging, account deletion, PII logging, or generating privacy policies and terms for GDPR (EU/UK), CCPA/CPRA and US state privacy laws, LGPD, PIPEDA, APAC privacy laws (PDPA, APPI, DPDP), COPPA, and Apple App Store or Google Play Store rules.
license: MIT
metadata:
  version: "1.2.0"
---

# Global Legal & Privacy Compliance Skill

Audit codebases and enforce privacy-by-design engineering controls across **GDPR (EU/UK)**, **CCPA/CPRA & US State Privacy Laws**, **LGPD (Brazil)**, **PIPEDA / Quebec Law 25 (Canada)**, **APAC Privacy Laws (PDPA, APPI, DPDP Act, Privacy Act)**, **COPPA**, and **Apple App Store / Google Play Store** requirements.

## 5 Non-Negotiable Technical Guardrails

1. **Zero Pre-Consent Tracking**:
   - Block all non-essential scripts, pixels, and SDKs (GA4, Meta Pixel, TikTok Pixel, PostHog, Mixpanel, Hotjar, Amplitude, Sentry Session Replay) before explicit opt-in consent.
   - Honor Global Privacy Control / Universal Opt-Out Mechanisms (`navigator.globalPrivacyControl === true` and `Sec-GPC: 1` HTTP header) automatically as an opt-out of sale/sharing/targeted advertising.
   - Set only strictly necessary cookies (CSRF, auth session, load balancer, consent state) prior to consent, with `Secure`, `HttpOnly` (where applicable), and `SameSite=Lax|Strict`.
2. **Granular & Unbundled Consent (Cookies + Signup Clickwrap)**:
   - Layer 1 cookie banner MUST present **Accept All** and **Reject All** with equal visual prominence (same button weight, contrast, and single-click path—no dark patterns or buried reject links), with category toggles (`analytics`, `marketing`, `preferences`) defaulted to `OFF` (`false`), and a persistent withdrawal control.
   - **Signup / Onboarding Clickwrap**: Require an **unchecked-by-default** checkbox confirming acceptance of Terms of Service and acknowledgment of the Privacy Policy (`terms_version`, `privacy_version`, and UTC timestamp stored server-side to protect developers).
   - **Strictly Unbundled Optional Consent**: Never bundle marketing emails, ad-audience sharing, or AI model training consent into Terms acceptance; keep optional consents in separate unchecked checkboxes that are never required to register or use core features.
3. **Full Account & Data Deletion Flow**:
   - Provide self-service **in-app account deletion** (mandatory for Apple App Store Guideline 5.1.1(v)) AND a **public web deletion URL** (mandatory for Google Play Store).
   - Cascade deletion across primary DB tables, Auth providers, object storage (avatars/uploads), caches/queues, and third-party processors (e.g., Stripe, Adyen, analytics).
   - Revoke OAuth tokens on deletion—explicitly revoke **Sign in with Apple** refresh/access tokens via Apple's `/auth/revoke` endpoint.
   - Anonymize or decouple records that must be kept by law (e.g., tax invoices, fraud logs) using `ON DELETE SET NULL` rather than retaining PII.
4. **Verifiable Consent Logging**:
   - Record every consent grant, update, and withdrawal in an append-only server-side audit log (`consent_id`, `subject_id` or `anonymous_id`, UTC `timestamp`, `policy_version`, `categories`, `method`, `gpc_signal`, and a **keyed HMAC-SHA256 hash of IP**—never raw IP in plain text unless legally required with bounded TTL).
   - Support DSAR access/export (machine-readable JSON) and erasure within statutory SLAs (15 days LGPD, 30 days / 1 month GDPR & APAC, 45 days CCPA/CPRA).
5. **PII Data Minimization, Purpose Limitation & Safe Logging**:
   - Collect only fields strictly required for the stated purpose; flag unencrypted or over-collected sensitive fields (government-issued IDs, health, biometrics, religion/ethnicity, financial credentials, precise geolocation).
   - **Purpose Limitation**: User data collected for core service delivery MUST NOT be repurposed for marketing blasts, CRM/ad-audience uploads, or AI model training without verifying a separate, explicit, server-persisted consent flag.
   - Redact PII, auth tokens, payment PANs, tax IDs/SSNs, and government-issued national IDs from application logs, stdout, and error trackers (`Sentry`, `Datadog`, `Pino`, `Winston`).
   - Enforce neutral age-gating / Verifiable Parental Consent (VPC) whenever minors below regional digital consent thresholds (COPPA `<13`, GDPR/US states `13–16`, or applicable local age thresholds) can access the service.

## Operator Stage Adaptation (Solo/Indie vs. Company)

- **Indie / Solo Dev / Pre-Launch Mode (Default when no legal entity exists)**:
  - Only require `[PROJECT_OR_DEVELOPER_NAME]`, `[CONTACT_EMAIL]` (e.g., dedicated support/Gmail alias), and `[COUNTRY_OR_JURISDICTION]`.
  - Do **NOT** demand or flag missing business registration, personal home street address, a formal DPO (GDPR Art. 37 requires a DPO only for public authorities or large-scale systematic monitoring/special-category processing), an EU/UK Representative, or SEO social links (`sameAs`).
  - Only add an informational note if the user plans to monetize on EU Apple App Store / Google Play (EU DSA trader disclosures may later require a business/PO Box mailing address).
- **Registered Company / Scale Mode**: Include registered legal entity name, business mailing address, and DPO / Regional Representative fields where statutory thresholds apply.

## 4-Step Audit Workflow

Execute these steps in order when auditing a repository:

### Step 1: Scan
Inspect the codebase systematically:
- **Dependencies & Env**: `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, `Gemfile`, `pubspec.yaml`, `Podfile`, `build.gradle`, `.env.example`.
- **Entry Points & Templates**: `index.html`, `_app.*`, `_document.*`, `layout.*`, `app.html`, `gtag`, `fbq`, `analytics`, `pixel`.
- **Consent, Cookies & Signup**: cookie banner components, signup/onboarding forms (check for pre-checked boxes, bundled Terms+Marketing text, and server-side `terms_version` logging), `document.cookie`, `localStorage`/`sessionStorage`, consent state managers, `Sec-GPC` / `globalPrivacyControl` handling.
- **Secondary Data Use & Pipelines**: outbound marketing email jobs, CRM/ad-audience syncs, and AI/LLM training or prompt-retention pipelines (verify explicit opt-in consent gates before secondary use).
- **Auth & Deletion**: account deletion routes/endpoints, SQL schemas/migrations (`ON DELETE` constraints), storage cleanup, OAuth revocation, public web deletion page.
- **Logging & Error Tracking**: `console.log`, `winston`, `pino`, `Sentry.init`, request body logging middleware.
- **Mobile Manifests**: `Info.plist`, `PrivacyInfo.xcprivacy`, `ATTrackingManager`, `AndroidManifest.xml`, AdMob/AppLovin/AppsFlyer SDKs.
- **Legal Pages**: `/privacy`, `/terms`, `/cookies`, `/delete-account`, sub-processor disclosures.

### Step 2: Flag
Report every concrete finding with:
- **Exact location**: `path/to/file:line`
- **Violated guardrail & regulation(s)** (e.g., `Guardrail #1 — GDPR Art. 6/7, CCPA/CPRA, LGPD Art. 7`)
- **Observed evidence**: exact code snippet or missing control.

### Step 3: Prioritize
Classify each finding:
- **`HIGH` (Launch Blocker)**: Pre-consent tracking firing on page load; bundled or pre-checked marketing/AI-training consent; secondary data use (marketing blasts, ad uploads, AI model training) without explicit opt-in verification; missing in-app/web account deletion; Sign in with Apple missing token revocation; unredacted secrets/government IDs/PII in logs; missing ATT/`PrivacyInfo.xcprivacy`; minor data collection without VPC; missing Privacy Policy.
- **`MEDIUM` (Compliance Gap)**: Unequal Reject/Accept button prominence; missing server-side versioned Terms/Privacy clickwrap record; missing consent audit ledger; missing GPC header/browser signal check; missing DSAR JSON export; unanonymized analytics retention; incomplete sub-processor disclosure.
- **`LOW` (Hardening & Hygiene)**: Missing cookie attribute hardening (`SameSite`/`Secure`); missing data retention TTL jobs; stale policy `last_updated` date; overly broad OAuth scopes.

### Step 4: Patch
When the user asks to fix or harden the codebase:
1. Read `references/technical-patterns.md` and apply minimal, framework-idiomatic patches starting with `HIGH` findings.
2. Add or update unit/integration checks where tests exist (consent gate default-denied, GPC opt-out, deletion cascade, log redaction).
3. Re-scan modified files to confirm no tracking leaks or unredacted PII remain.

## Reference Library (Load Only When Needed)

| Reference File | Load When... |
|---|---|
| `references/regulations-matrix.md` | Comparing global jurisdiction rules, DSAR/breach SLAs (GDPR, CCPA/US states, LGPD, Canada, APAC), COPPA/AADC youth rules, or Apple/Google Store rules. |
| `references/technical-patterns.md` | Writing or patching Consent Gates (GA4/Meta Pixel/GPC), equal-weight banners, HMAC consent logs, cascade deletion SQL/TS, Pino log redaction, or DSAR export. |
| `references/legal-templates.md` | Auto-detecting sub-processors from `package.json`/`.env.example` or drafting Privacy Policy, Terms of Service, or Cookie Policy pages. |

## Audit Report Output Format

Present audit findings using this structure:

1. **Executive Summary**: Scope scanned, detected third-party processors, and counts by severity (`HIGH` / `MEDIUM` / `LOW`).
2. **Findings Table**: `| Severity | File:Line | Guardrail | Regulation(s) | Issue & Fix Summary |`
3. **Remediation Plan**: Ordered patches (or applied diffs if patching was requested).
4. **Notice**: Include a brief reminder that this audit assists with technical privacy engineering best practices and does not constitute formal legal advice.
