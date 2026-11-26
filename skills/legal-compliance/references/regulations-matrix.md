# Global Privacy & App Store Regulations Matrix

Quick reference for mapping engineering controls to legal mandates across major international jurisdictions and mobile app marketplaces.

## Global Master Comparison

| Requirement | GDPR (EU/EEA & UK) | CCPA / CPRA & US State Laws | LGPD (Brazil) | APAC (PDPA, APPI, DPDP, Privacy Act) | PIPEDA & Law 25 (Canada) | COPPA & Youth Privacy |
|---|---|---|---|---|---|---|
| **Scope / Trigger** | EU/EEA/UK residents or EU/UK establishment | Revenue/volume thresholds across CA, VA, CO, CT, TX, etc. | Processing in Brazil or targeting individuals in Brazil | Data controllers/processors operating in or serving APAC markets (SG, JP, IN, AU, ASEAN, etc.) | Commercial activity in Canada; strict privacy-by-default in Quebec (Law 25) | Services directed to children (`<13` COPPA; `<18` UK AADC) or with actual knowledge |
| **Default Consent Model** | **Opt-in** prior to non-essential processing/cookies | **Opt-out** of Sale/Sharing/Targeted Ads (**Opt-in** for `<16` & sensitive data in several states) | **Opt-in** or strict statutory lawful basis (Art. 7) | **Opt-in** / clear notice & purpose limitation (explicit consent for sensitive data) | **Meaningful consent**; Quebec Law 25 requires **opt-in** for profiling/tracking | **Strict Opt-in** via Verifiable Parental Consent (VPC) |
| **GPC / Universal Opt-Out** | Valid withdrawal/objection signal | **Mandatory** in CA, CO, CT, TX, etc. (`Sec-GPC: 1` & `navigator.globalPrivacyControl`) | Valid revocation signal | Recommended universal opt-out baseline | Recommended; supports Law 25 privacy-by-default | Not applicable (VPC required before collection) |
| **DSAR SLA (Access/Delete)** | 1 month (extendable by 2 months if complex) | **45 days** (extendable by 45 days with notice) | **15 days** (confirmed full access) | Typically **30 days** / without undue delay (varies by country) | **30 days** | Promptly upon verified parent request |
| **Breach Notification SLA** | **72 hours** to DPA; undue delay to users if high risk | Expedient notice; state AG thresholds vary | Reasonable / **3 business days** (ANPD rule) | **72 hours** to prompt notice depending on jurisdiction | As soon as feasible to OPC/CAI & affected users | Standard breach rules + parent notice |
| **Age Thresholds** | 16 default (member states may set 13–15) | `<13` COPPA; `13–15` opt-in for Sale/Sharing (CA) | `<12` child / `12–18` adolescent (parental consent for `<12`) | Typically `13–18` depending on local civil/digital consent rules | `<14` parental consent (Quebec Law 25) | **<13** VPC (COPPA); `<18` best-interests design (UK AADC) |
| **Maximum Penalties** | Up to €20M or 4% global annual turnover | $2,500–$7,500 per violation + private right of action for breaches | Up to 2% Brazil revenue (capped at R$50M per infraction) | Significant statutory fines (e.g., up to 10% turnover SG, ₹250 Cr IN, AU$50M+ AU) | Up to CAD $25M or 4% global revenue (Law 25) | >$50,000+ civil penalties per violation (FTC) |

---

## Key Engineering Nuances by Region

### 1. Europe & UK (GDPR & ePrivacy Directive)
- **Lawful Basis (Art. 6)**: Never bundle analytics/marketing consent inside Terms of Service acceptance. Contractual necessity only covers features strictly needed to deliver the service.
- **Special Category Data (Art. 9)**: Health, biometric identifiers (faceprints/voiceprints), genetic data, religion, ethnicity, political opinions, and sexual orientation require explicit consent and heightened encryption/access controls.
- **Right to Erasure (Art. 17) & Portability (Art. 20)**: Provide self-service deletion and machine-readable JSON/CSV export of user-provided data.
- **International Transfers (Chapter V)**: Document cross-border transfers via Standard Contractual Clauses (SCCs) or UK/EU adequacy frameworks in the Privacy Policy.
- **Cookie Banner & Validity Benchmarks (EDPB / CNIL / ICO)**: First-layer banners with "Accept All" must include an equally prominent "Reject All" button. Re-prompt consent choices after **6 months** (CNIL/ICO benchmark) and cap optional tracking cookie lifespans at **13 months** (CNIL guideline).
- **Log Retention (Art. 5(1)(e) Storage Limitation)**: GDPR specifies no fixed day count; enforce automated TTLs per log class—ephemeral app/debug logs (typically **7–30 days**), standard security/access logs (**6–12 months** per CNIL), and cardholder-environment audit logs (**minimum 12 months** with 3 months immediately searchable per PCI DSS Req. 10, justified under Art. 6(1)(c)).

### 2. United States (CCPA/CPRA, State Privacy Laws & COPPA)
- **Global Privacy Control (GPC) / UOOM**: Browsers and extensions send `navigator.globalPrivacyControl === true` (client) and `Sec-GPC: 1` (HTTP header). When detected, immediately suppress ad-tech pixels (`Meta`, `TikTok`, `Google Ads` remarketing, data brokers) and log the GPC opt-out state without showing a nagging re-enable popup.
- **"Your Privacy Choices" / "Do Not Sell or Share"**: Required footer link when ad-tech or cross-context behavioral advertising SDKs are present ("Share" explicitly covers retargeting pixels even when no money changes hands).
- **Multi-State Alignment**: States such as Virginia, Colorado, Connecticut, Texas, Oregon, and Washington (MHMDA) enforce strict sensitive data opt-ins (precise geolocation, biometrics, consumer health data).
- **COPPA & Youth**: Ask for birth year/date neutrally without nudging users to enter an older age (do NOT pre-fill an adult birth year). For `<13` without VPC, disable cookies, IDFA/AAID, behavioral ads, and persistent tracking identifiers.

### 3. Latin America (Brazil LGPD)
- **Fast DSAR Turnaround**: LGPD (Art. 19) mandates a **15-day** response window for complete data access requests—automated self-service JSON export keeps engineering compliant without manual support bottlenecks.
- **Breach Notification & Incident Register (ANPD Resolution CD/ANPD No. 15/2024)**: Notify ANPD and affected individuals within **3 business days** (6 business days for small agents) for incidents posing relevant risk, and retain an internal register of all security incidents for at least **5 years**.
- **Explicit Lawful Basis & DPO**: Publish a clear Data Protection Officer (*Encarregado*) contact email and document all 10 lawful bases accurately.

### 4. Asia-Pacific (PDPA, APPI, DPDP Act, Australia Privacy Act)
- **Cross-Border Transfer Controls**: Japan (APPI), Singapore/ASEAN (PDPA), India (DPDP Act), and Australia (APP 8) require transparent disclosure of overseas sub-processors and equivalent data protection safeguards.
- **Government IDs & Sensitive Categories**: Never retain raw uploads of national IDs, passports, or tax cards beyond verification; mask or purge document images immediately after KYC checks and keep sensitive attributes (biometrics, health, religion) encrypted at rest.
- **Notice & Consent Granularity**: Present clear, localized or plain-language purpose statements prior to collection, with easy withdrawal parity.

### 5. Canada (PIPEDA & Quebec Law 25)
- **Privacy by Default (Law 25)**: Profiling, geolocation, and non-essential tracking features MUST be turned **OFF** by default and activated only through an affirmative user action.
- **Privacy Officer & Impact Assessments**: Publish Privacy Officer contact details and document cross-border data flows outside Quebec/Canada.

---

## Apple App Store & Google Play Store Mandates

| Store Control | Apple App Store Requirement | Google Play Store Requirement | Engineering Check |
|---|---|---|---|
| **Account Deletion (In-App)** | **Mandatory** (Guideline 5.1.1(v)) for any app supporting account creation; must permanently delete account, not merely deactivate; remind users with active IAP subscriptions that Apple ID billing continues until canceled | **Mandatory** inside the app if accounts can be created in-app | Verify UI button + backend cascade endpoint; never replace with a "contact support email" link |
| **Account Deletion (Web URL)** | Recommended | **Mandatory** public web URL listed in Play Console where users can request deletion without reinstalling the app (must load without a login wall; may be an automated portal or a functional web/support request form honored by the team) | Verify `/delete-account` or `/privacy/delete` route works independently of app binary |
| **Sign in with Apple Revocation** | **Mandatory** for apps using Sign in with Apple: must call Apple `/auth/revoke` token revocation API during account deletion | N/A | Inspect deletion handler for Apple OAuth `refresh_token` / `access_token` revocation |
| **Tracking Permission** | **ATT Framework** (`ATTrackingManager.requestTrackingAuthorization`) + `NSUserTrackingUsageDescription` in `Info.plist` before accessing IDFA or cross-app tracking | Ad ID permission declaration (`com.google.android.gms.permission.AD_ID`); Families Policy bans AAID for kids | Ensure ATT prompt appears before any Meta/AppsFlyer/AdMob personalized tracking initializes |
| **Privacy Manifests & Disclosures** | `PrivacyInfo.xcprivacy` declaring Required Reason APIs (`UserDefaults`, file timestamps, disk space, system boot time) & tracking domains + App Privacy Nutrition Labels | Data Safety Form accurately matching every SDK's collection, sharing, encryption in transit, and deletion support | Audit `Podfile` / `Package.swift` / `build.gradle` SDKs against declared Data Safety & Nutrition Labels |

---

## Strictest-Common-Denominator Global Baseline

Implement this unified baseline once so every major jurisdiction is satisfied simultaneously:

1. **Default-Deny Non-Essential Tracking**: Load analytics/marketing scripts only after explicit opt-in AND when GPC (`Sec-GPC: 1`) is not active.
2. **Equal-Prominence Consent UI**: Single-click "Reject All" alongside "Accept All" + category toggles (`OFF` by default) + persistent settings link.
3. **Full Cascade Deletion + Web Endpoint**: In-app + public web deletion flow removing DB, Auth, Storage, and third-party processor data, plus Apple token revocation.
4. **Fast Automated DSAR Export**: Self-service JSON export (satisfies 15-day LGPD, 30-day GDPR/APAC/PIPEDA, and 45-day CCPA timelines).
5. **Immutable Consent Audit Trail & Log Redaction**: Log timestamp, policy version, categories, method, GPC flag, and HMAC-hashed IP; strip tokens, emails, PANs, and government IDs before logs leave the process.
