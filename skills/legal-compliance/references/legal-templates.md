# Legal Document Templates & Sub-Processor Auto-Detection

> **Legal Notice**: These starter templates reflect common privacy engineering practices across GDPR (EU/UK), CCPA/CPRA & US state privacy laws, LGPD (Brazil), PIPEDA/Law 25 (Canada), APAC privacy frameworks, COPPA, and Apple/Google store disclosures. They are **not formal legal advice** and must be reviewed by qualified legal counsel before publication.

---

## 1. Auto-Detecting Sub-Processors from the Codebase

Before filling `[PLACEHOLDER]` tags in the templates below, scan the repository to build an accurate inventory of third-party data processors:

1. **Manifests**: Inspect `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, `pubspec.yaml`, `Podfile`, `ios/*/Info.plist`, and `android/app/build.gradle`.
2. **Environment Templates**: Inspect `.env.example`, `.env.local.example`, `docker-compose.yml`, and deployment configs (`vercel.json`, `wrangler.toml`, `fly.toml`).
3. **HTML / Layout Scripts**: Search for `<script src=...>` tags, `gtag`, `fbq`, `ttq`, `posthog`, `mixpanel`, `hotjar`, `clarity`.

### Package & Env-Var -> Sub-Processor Mapping Table

| Detected Package / Env Var / SDK | Third-Party Sub-Processor | Purpose Category |
|---|---|---|
| `@vercel/analytics`, `VERCEL_*` | Vercel Inc. | Hosting, Edge Network, Telemetry |
| `@aws-sdk/*`, `AWS_ACCESS_KEY_ID` | Amazon Web Services (AWS) | Cloud Infrastructure & Object Storage |
| `@google-cloud/*`, `GOOGLE_APPLICATION_CREDENTIALS` | Google Cloud Platform (GCP) | Cloud Infrastructure & Storage |
| `@azure/*`, `AZURE_*` | Microsoft Azure | Cloud Infrastructure & Storage |
| `wrangler`, `CLOUDFLARE_*` | Cloudflare, Inc. | CDN, WAF, DNS, Workers |
| `@supabase/supabase-js`, `SUPABASE_URL` | Supabase, Inc. | Authentication & PostgreSQL Database |
| `firebase`, `firebase-admin`, `FIREBASE_*` | Google Firebase | Authentication, Database, Push/Crashlytics |
| `@auth0/*`, `AUTH0_*` | Okta / Auth0 | Identity & Authentication |
| `@clerk/*`, `CLERK_*` | Clerk, Inc. | Identity & Session Management |
| `stripe`, `@stripe/*`, `STRIPE_SECRET_KEY` | Stripe, Inc. | Payment Processing & Fraud Prevention |
| `@adyen/*`, `ADYEN_*` | Adyen N.V. | Global Payment Processing |
| `@paypal/*`, `braintree`, `PAYPAL_*` | PayPal / Braintree | Payment Processing |
| `@paddle/*`, `PADDLE_*` | Paddle.com | Merchant of Record & Billing |
| `react-native-purchases`, `REVENUECAT_*` | RevenueCat, Inc. | In-App Subscription Management |
| `gtag`, `react-ga4`, `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Google Analytics (GA4) | Product Analytics (Requires Consent Gate) |
| `posthog-js`, `posthog-node`, `POSTHOG_KEY` | PostHog, Inc. | Product Analytics & Session Replay |
| `mixpanel`, `MIXPANEL_TOKEN` | Mixpanel, Inc. | Event Analytics |
| `fbq`, `react-facebook-pixel`, `META_PIXEL_ID` | Meta Platforms, Inc. | Advertising & Attribution (Requires Consent Gate) |
| `@sentry/*`, `SENTRY_DSN` | Functional Software (Sentry) | Error Monitoring (Disable Replay / Scrub PII) |
| `dd-trace`, `@datadog/*`, `DD_API_KEY` | Datadog, Inc. | Observability & APM (Scrub PII) |
| `resend`, `RESEND_API_KEY` | Resend, Inc. | Transactional Email Delivery |
| `@sendgrid/mail`, `SENDGRID_API_KEY` | Twilio SendGrid | Transactional Email Delivery |
| `twilio`, `TWILIO_ACCOUNT_SID` | Twilio Inc. | SMS / OTP Verification |
| `openai`, `OPENAI_API_KEY` | OpenAI, L.L.C. | AI Processing (Disclose prompt data handling) |
| `@anthropic-ai/sdk`, `ANTHROPIC_API_KEY` | Anthropic, PBC | AI Processing (Disclose prompt data handling) |
| `@google/genai`, `GEMINI_API_KEY` | Google Gemini API | AI Processing (Disclose prompt data handling) |

---

## 1B. Choose Operator Profile Before Generating

Before filling templates, pick the profile matching the project's stage. **Never ask an individual/pre-launch developer to invent a company registration, appoint an unnecessary DPO, or expose their personal home street address:**

- **Mode A — Indie / Solo Dev / Pre-Launch (Default when no company is registered)**:
  - Use `[OPERATOR_OR_DEVELOPER_NAME]` (e.g., `Acme App (operated by Alex Dev)`), `[PRIVACY_EMAIL]` (a dedicated support/project email), and `[COUNTRY_OR_JURISDICTION]` (e.g., `Thailand`, `United States`).
  - Omit Registered Business Address, DPO, and Regional Representative lines unless monetizing in EU app stores (where EU DSA trader disclosures may require a PO Box or business address).
- **Mode B — Registered Company / Scale**:
  - Use full legal entity name, official registered/mailing address, and DPO / Regional Representative (if crossing GDPR Art. 37 / Art. 27 thresholds).

---

## 2. Privacy Policy Template

```markdown
# Privacy Policy

**Effective Date:** [EFFECTIVE_DATE]
**Last Updated:** [LAST_UPDATED_DATE]

[OPERATOR_OR_COMPANY_NAME] ("we", "us", or "our") operates [PRODUCT_OR_APP_NAME] (the "Service") at [WEBSITE_URL] and on [MOBILE_PLATFORMS]. This Privacy Policy explains how we collect, use, disclose, and protect personal data under applicable global privacy laws, including the EU/UK GDPR, US state privacy laws (such as the CCPA/CPRA), Brazil's LGPD, Canada's PIPEDA and Quebec Law 25, applicable APAC privacy frameworks, and COPPA.

## 1. Data Controller & Contact Details
- **Operator / Controller:** [OPERATOR_OR_COMPANY_NAME]
- **Jurisdiction / Country:** [COUNTRY_OR_JURISDICTION]
- **Privacy & Support Email:** [PRIVACY_EMAIL]
<!-- Include the two lines below ONLY for Mode B (Registered Company / when legally required): -->
- **Business Mailing Address (if registered):** [COMPANY_MAILING_OR_PO_BOX_ADDRESS]
- **DPO / Regional Representative (if applicable):** [OPTIONAL_DPO_OR_REP_CONTACT]

## 2. Personal Data We Collect
We collect only the minimum personal data needed to provide and secure the Service:
- **Account & Identity Data:** [e.g., name, email address, hashed password, OAuth provider ID].
- **Billing & Transaction Data:** Processed via [PAYMENT_PROCESSOR_NAME]; we store [e.g., invoice totals, last 4 card digits, subscription status] and never store full card numbers.
- **Usage & Technical Data:** [e.g., device type, browser version, truncated/hashed IP address, error logs].
- **Analytics & Marketing Data (Optional / Consent-Gated):** Collected only after you opt in via our Cookie & Privacy Settings (and disabled automatically when Global Privacy Control is active).
- **AI Feature Inputs (if applicable):** [Describe whether prompts/files sent to AI_PROVIDER_NAME are used to train models or retained under zero-data-retention terms].

## 3. Lawful Bases for Processing
Where required by applicable law (including GDPR, UK GDPR, LGPD, and APAC regimes), we process personal data only on valid legal grounds:
- **Contractual Necessity:** To create your account, process payments, and deliver requested features.
- **Explicit Consent:** For non-essential analytics cookies, marketing pixels, push marketing, and any sensitive personal data. You may withdraw consent at any time without affecting prior lawful processing.
- **Legal Obligation:** To retain tax invoices, prevent fraud, and comply with statutory orders.
- **Legitimate Interests:** To maintain application security, prevent abuse, and debug crashes (balanced against your privacy rights).

## 4. Third-Party Sub-Processors & International Transfers
We share data only with vetted service providers bound by data processing agreements:

| Provider | Purpose | Processing Region |
|---|---|---|
| [SUBPROCESSOR_1] | [PURPOSE_1] | [REGION_1] |
| [SUBPROCESSOR_2] | [PURPOSE_2] | [REGION_2] |

Because we operate globally, personal data may be processed in countries outside your country of residence. Where required, we rely on Standard Contractual Clauses (SCCs), adequacy decisions, or equivalent statutory transfer safeguards.

## 5. Data Retention
- **Active Accounts:** Retained while your account remains active.
- **Application & Error Logs:** Automatically purged after [APP_LOG_RETENTION_DAYS, e.g., 7–30] days.
- **Security & Access Audit Logs:** Retained for [SECURITY_LOG_RETENTION_MONTHS, e.g., 6 months (CNIL baseline), or 12 months where subject to PCI DSS Requirement 10].
- **Security Incident / Breach Register:** Retained for [INCIDENT_LOG_RETENTION_YEARS, e.g., 5] years where required by law (such as Brazil ANPD Resolution No. 15/2024).
- **Consent Audit Logs:** Retained for [CONSENT_RETENTION_YEARS, e.g., 3–5] years to demonstrate compliance.
- **Accounting / Tax Invoices:** Retained for [TAX_RETENTION_YEARS, e.g., 5–7] years as required by law, with personal identifiers decoupled upon account deletion.

## 6. Account & Data Deletion
You can permanently delete your account and associated personal data at any time:
- **In-App:** Go to [IN_APP_DELETION_PATH, e.g., Settings -> Account -> Delete Account].
- **Web Portal:** Visit [PUBLIC_WEB_DELETION_URL] (also accessible without installing the mobile app).
- **Email Request:** Contact [PRIVACY_EMAIL].

Deletion cascades across our databases, file storage, active sessions, OAuth connections (including revoking Sign in with Apple tokens), and connected processors within [DELETION_SLA_DAYS, e.g., 15–30] days.

## 7. Your Global Privacy Rights
Depending on your jurisdiction, you may have the right to:
- **Access & Portability:** Request confirmation of processing and a copy of your personal data in machine-readable JSON format.
- **Rectification:** Correct inaccurate or incomplete personal data.
- **Erasure ("Right to be Forgotten"):** Request permanent deletion of your data.
- **Withdraw Consent / Object / Restrict:** Opt out of non-essential processing, profiling, or targeted advertising at any time.
- **US State Rights (CCPA/CPRA & Equivalent State Laws):** We do not sell personal data for money. Where analytics or advertising tags constitute "sharing" or "targeted advertising", you may opt out via **Your Privacy Choices** or by enabling Global Privacy Control (`GPC`) in your browser. You also have the right to appeal denied privacy requests by emailing [PRIVACY_EMAIL].
- **Complaint:** Lodge a complaint with your local data protection authority (e.g., EU/UK DPA, Brazil ANPD, Canada OPC/CAI, US State AG/CPPA, or local APAC authority).

## 8. Children's Privacy
[CHOOSE ONE:]
- *General Audience:* The Service is not directed to children under [AGE_THRESHOLD, e.g., 13 / 16 depending on jurisdiction], and we do not knowingly collect data from them without required parental or guardian consent. If we learn a child has provided personal data without authorization, we delete it promptly.
- *Youth / Child-Directed:* Describe your Verifiable Parental Consent flow and parental review/deletion contact at [PRIVACY_EMAIL].

## 9. Changes to This Policy
We will notify you of material updates via [NOTIFICATION_METHOD, e.g., email or in-app banner] and update the "Last Updated" date above.
```

---

## 3. Terms of Service Template

```markdown
# Terms of Service

**Effective Date:** [EFFECTIVE_DATE]

Welcome to [PRODUCT_OR_APP_NAME], operated by [OPERATOR_OR_COMPANY_NAME] ("we", "us"). By accessing or using [WEBSITE_URL] or our mobile applications (the "Service"), you agree to these Terms.

## 1. Eligibility & Accounts
- You must be at least [MINIMUM_AGE, e.g., 18, or 13+ with parent/guardian consent] to use the Service.
- You are responsible for safeguarding your credentials and all activity under your account.

## 2. Subscriptions, Billing & Refunds
- Paid plans are billed via [PAYMENT_PROCESSOR_NAME / APPLE_APP_STORE / GOOGLE_PLAY] on a [BILLING_CYCLE] basis.
- Subscriptions renew automatically unless canceled before the end of the current billing period via [BILLING_MANAGEMENT_URL].
- Refunds are governed by [REFUND_POLICY_SUMMARY_AND_STORE_RULES].

## 3. Acceptable Use
You agree not to:
- Reverse-engineer, scrape without authorization, overload, or bypass security or rate controls of the Service.
- Upload unlawful, infringing, abusive, or malicious content.
- Use the Service to process prohibited sensitive personal data unless expressly permitted in writing.

## 4. Intellectual Property & User Content
- We retain all rights in the Service software, trademarks, and documentation.
- You retain ownership of content you upload ("User Content") and grant us a limited, non-exclusive license to host, process, and display it solely to operate the Service.

## 5. Privacy & Account Termination
- Your privacy is governed by our [Privacy Policy](PRIVACY_POLICY_URL).
- You may terminate your account at any time via [PUBLIC_WEB_DELETION_URL] or in-app settings. We may suspend accounts that materially violate these Terms or pose security risks.

## 6. Disclaimers & Limitation of Liability
- The Service is provided "AS IS" and "AS AVAILABLE" without warranties of uninterrupted operation, to the maximum extent permitted by applicable law.
- Nothing in these Terms limits liability where exclusion is prohibited by applicable consumer or data protection law.

## 7. Governing Law & Contact
- These Terms are governed by the laws of [GOVERNING_JURISDICTION], without overriding mandatory consumer protections in your country of residence.
- Questions? Contact [LEGAL_OR_SUPPORT_EMAIL].
```

---

## 4. Cookie & Tracking Policy Template

```markdown
# Cookie & Tracking Policy

**Last Updated:** [LAST_UPDATED_DATE]

This Cookie Policy explains how [OPERATOR_OR_COMPANY_NAME] uses cookies, local storage, and similar SDK technologies on [PRODUCT_OR_APP_NAME] ([WEBSITE_URL]).

## 1. How We Obtain Consent
Non-essential cookies and tracking pixels are **blocked by default**. They load only after you explicitly click "Accept All" or enable specific categories in **Cookie & Privacy Settings**. We automatically honor **Global Privacy Control (GPC)** browser signals as an opt-out of marketing/sharing technologies.

Consent choices are re-confirmed every [CONSENT_RENEWAL_MONTHS, e.g., 6] months (or sooner if our tracking vendors or purposes change), and optional tracking cookies have a maximum lifespan of [TRACKING_COOKIE_MAX_MONTHS, e.g., 13] months.

## 2. Categories of Technologies We Use

| Category | Default State | Purpose | Examples |
|---|---|---|---|
| **Strictly Necessary** | Always Active | Authentication, CSRF protection, load balancing, storing your consent choice | `[e.g., session_id, csrf_token, app_consent_v1]` |
| **Analytics** | Off (Opt-In) | Understanding aggregated feature usage and performance | `[e.g., _ga, ph_* — or "None"]` |
| **Marketing** | Off (Opt-In) | Measuring ad campaigns and preventing duplicate ads | `[e.g., _fbp, _gcl_au — or "None"]` |
| **Preferences** | Off (Opt-In) | Remembering UI theme or language choices | `[e.g., ui_theme, locale]` |

## 3. Managing or Withdrawing Consent
You can change or withdraw your consent at any time by clicking **Cookie & Privacy Settings** in the site footer or clearing cookies in your browser settings. Withdrawing consent immediately stops non-essential trackers and removes previously set optional cookies.

## 4. Contact
Questions about our use of cookies may be sent to [PRIVACY_EMAIL].
```
