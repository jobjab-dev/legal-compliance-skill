# Privacy & Global Legal Compliance Instructions (GitHub Copilot)

When generating, reviewing, or auditing code in this repository, enforce privacy-by-design compliance across **GDPR (EU/UK)**, **CCPA/CPRA & US State Laws**, **LGPD (Brazil)**, **PIPEDA / Law 25 (Canada)**, **APAC Privacy Laws (PDPA, APPI, DPDP, Privacy Act)**, **COPPA**, and **Apple App Store / Google Play Store** rules.

## Mandatory Engineering Guardrails

1. **Zero Pre-Consent Tracking**:
   - NEVER inject or initialize GA4 (`gtag`), Meta Pixel (`fbq`), TikTok Pixel, PostHog, Mixpanel, Hotjar, or Sentry Session Replay before explicit opt-in consent.
   - Check `navigator.globalPrivacyControl === true` (client) and `Sec-GPC: 1` (server) and suppress marketing/sharing pixels automatically.
2. **Equal-Weight Cookie Banner & Unbundled Signup Clickwrap**:
   - Present **Reject All** and **Accept All** with identical visual weight on Layer 1, keeping optional categories (`analytics`, `marketing`, `preferences`) defaulted to `false` with a persistent withdrawal button.
   - Require an unchecked-by-default Terms & Privacy checkbox on signup (`terms_version`, `privacy_version`, UTC timestamp saved server-side). Keep marketing/AI-training checkboxes separate, unchecked, and strictly optional.
3. **Full Account & Data Deletion**:
   - Ensure both an **in-app deletion flow** (Apple 5.1.1(v)) and a **public web deletion URL** (Google Play) exist.
   - Cascade hard-deletion across DB (`ON DELETE CASCADE`), object storage, Auth provider, sessions, and third-party processors (e.g., Stripe, Adyen). Decouple legally required tax invoices via `ON DELETE SET NULL` with no PII.
   - Explicitly revoke Sign in with Apple OAuth tokens (`https://appleid.apple.com/auth/revoke`) during deletion.
4. **Verifiable Consent Logging & DSAR**:
   - Persist consent changes in an append-only ledger (`consent_id`, `subject_id`/`anonymous_id`, UTC timestamp, `policy_version`, `categories`, `method`, `gpc_signal`, HMAC-SHA256 IP hash).
   - Provide an authenticated JSON DSAR export omitting password hashes and internal secrets within statutory SLAs (15–45 days depending on region).
5. **PII Minimization, Purpose Limitation & Log Redaction**:
   - Never log raw `req.body`, `authorization`/`cookie` headers, emails, API keys, PANs, SSNs/tax IDs, or government-issued national IDs.
   - Never repurpose user data for marketing blasts, CRM/ad uploads, or AI model training without checking a separate, explicit, server-persisted consent flag.
   - Minimize and encrypt sensitive data (government IDs, biometrics, health, precise geolocation) and purge KYC uploads promptly after verification.
   - Enforce neutral age-gating / Verifiable Parental Consent when minors under 13 (COPPA) or regional consent thresholds may use the app.

## Solo / Indie Dev Mode (Pre-Launch / Unincorporated)
- If no legal entity exists, require only project/developer name, contact email, and country/jurisdiction. Do NOT ask for company registration, personal home street address, a formal DPO (only needed at large scale under GDPR Art. 37), or SEO social links (`sameAs`).

## Audit Order & Triage

Follow **Scan -> Flag (`file:line` + regulation) -> Prioritize (`HIGH` / `MEDIUM` / `LOW`) -> Patch**:
- **HIGH**: Pre-consent tracking, bundled/pre-checked optional consent, secondary data use without opt-in, missing in-app/web account deletion, missing Apple token revocation, PII in logs, missing ATT/`PrivacyInfo.xcprivacy`.
- **MEDIUM**: Asymmetric cookie UI, missing versioned Terms clickwrap record, missing consent ledger, missing GPC handling, missing DSAR export.
- **LOW**: Cookie attribute hardening (`SameSite`/`Secure`), missing retention TTL jobs.

*Note: Technical engineering guidance only; not formal legal advice.*
