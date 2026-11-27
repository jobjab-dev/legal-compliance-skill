# Technical Compliance Patterns & Anti-Patterns

Production-ready patterns for enforcing privacy guardrails in web and backend codebases.

---

## 1. Consent Gate & Global Privacy Control (TypeScript)

### DON'T: Unconditional Script Injection
```html
<!-- VIOLATION: Fires tracking & sets _ga/_fbp cookies before user consent and ignores GPC -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### DO: Default-Denied Consent Manager + GPC + Dynamic Script Loader
```ts
// src/lib/consent-manager.ts
export type ConsentCategories = {
  necessary: true; // Always true; cannot be disabled
  analytics: boolean;
  marketing: boolean;
  preferences: boolean;
};

export interface ConsentState {
  version: string;
  updatedAt: string;
  gpcEnforced: boolean;
  categories: ConsentCategories;
}

const STORAGE_KEY = 'app_consent_v1';
const POLICY_VERSION = '2026-01';

declare global {
  interface Navigator {
    globalPrivacyControl?: boolean;
  }
  interface Window {
    dataLayer?: unknown[];
    gtag?: (...args: unknown[]) => void;
    fbq?: (...args: unknown[]) => void;
    _fbq?: unknown;
  }
}

export function isGpcActive(): boolean {
  if (typeof navigator === 'undefined') return false;
  return navigator.globalPrivacyControl === true;
}

export function getDefaultCategories(): ConsentCategories {
  return {
    necessary: true,
    analytics: false,
    marketing: false,
    preferences: false,
  };
}

export function readConsentState(): ConsentState | null {
  if (typeof window === 'undefined') return null;
  try {
    const raw = window.localStorage.getItem(STORAGE_KEY);
    if (!raw) return null;
    const parsed = JSON.parse(raw) as ConsentState;
    if (isGpcActive()) {
      // GPC legally overrides marketing/sharing consent
      parsed.gpcEnforced = true;
      parsed.categories.marketing = false;
    }
    return parsed;
  } catch {
    return null;
  }
}

export function initGoogleConsentDefault(): void {
  if (typeof window === 'undefined') return;
  window.dataLayer = window.dataLayer || [];
  window.gtag = function gtag(...args: unknown[]) {
    window.dataLayer?.push(args);
  };
  // Must run BEFORE any Google tag loads
  window.gtag('consent', 'default', {
    ad_storage: 'denied',
    ad_user_data: 'denied',
    ad_personalization: 'denied',
    analytics_storage: 'denied',
    wait_for_update: 500,
  });
}

function loadScriptOnce(id: string, src: string): void {
  if (document.getElementById(id)) return;
  const script = document.createElement('script');
  script.id = id;
  script.async = true;
  script.src = src;
  document.head.appendChild(script);
}

function clearNonEssentialCookies(prefixes: string[]): void {
  const cookies = document.cookie.split(';');
  const hostParts = window.location.hostname.split('.');
  const domains = [window.location.hostname];
  if (hostParts.length >= 2) {
    domains.push(`.${hostParts.slice(-2).join('.')}`);
  }

  for (const cookie of cookies) {
    const name = cookie.split('=')[0]?.trim();
    if (!name) continue;
    if (prefixes.some((prefix) => name === prefix || name.startsWith(prefix))) {
      for (const domain of domains) {
        document.cookie = `${name}=; Max-Age=0; path=/; domain=${domain}; SameSite=Lax`;
      }
      document.cookie = `${name}=; Max-Age=0; path=/; SameSite=Lax`;
    }
  }
}

export async function applyConsent(
  input: Omit<ConsentCategories, 'necessary'>,
  method: 'banner_accept_all' | 'banner_reject_all' | 'preferences_save' | 'gpc_auto'
): Promise<ConsentState> {
  const gpcEnforced = isGpcActive();
  const categories: ConsentCategories = {
    necessary: true,
    analytics: input.analytics,
    marketing: gpcEnforced ? false : input.marketing,
    preferences: input.preferences,
  };

  const state: ConsentState = {
    version: POLICY_VERSION,
    updatedAt: new Date().toISOString(),
    gpcEnforced,
    categories,
  };

  window.localStorage.setItem(STORAGE_KEY, JSON.stringify(state));

  // Sync Google Consent Mode v2
  if (!window.gtag) initGoogleConsentDefault();
  window.gtag?.('consent', 'update', {
    analytics_storage: categories.analytics ? 'granted' : 'denied',
    ad_storage: categories.marketing ? 'granted' : 'denied',
    ad_user_data: categories.marketing ? 'granted' : 'denied',
    ad_personalization: categories.marketing ? 'granted' : 'denied',
  });

  if (categories.analytics) {
    const gaId = process.env.NEXT_PUBLIC_GA_MEASUREMENT_ID;
    if (gaId) {
      loadScriptOnce('ga4-loader', `https://www.googletagmanager.com/gtag/js?id=${encodeURIComponent(gaId)}`);
      window.gtag?.('js', new Date());
      window.gtag?.('config', gaId, { anonymize_ip: true });
    }
  } else {
    clearNonEssentialCookies(['_ga', '_gid', '_gat']);
  }

  if (categories.marketing && !gpcEnforced) {
    const pixelId = process.env.NEXT_PUBLIC_META_PIXEL_ID;
    if (pixelId && !window.fbq) {
      loadScriptOnce('meta-pixel-loader', 'https://connect.facebook.net/en_US/fbevents.js');
      const fbqFn = function (...args: unknown[]) {
        (fbqFn as unknown as { queue: unknown[] }).queue.push(args);
      };
      (fbqFn as unknown as { queue: unknown[]; loaded: boolean; version: string }).queue = [];
      (fbqFn as unknown as { loaded: boolean }).loaded = true;
      (fbqFn as unknown as { version: string }).version = '2.0';
      window.fbq = fbqFn;
      window.fbq('init', pixelId);
      window.fbq('track', 'PageView');
    }
  } else {
    clearNonEssentialCookies(['_fbp', '_fbc']);
  }

  // Persist verifiable audit trail server-side
  await fetch('/api/privacy/consent', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      policyVersion: POLICY_VERSION,
      categories,
      method,
      gpcSignal: gpcEnforced,
    }),
    keepalive: true,
  });

  return state;
}
```

### Server-Side `Sec-GPC` Middleware Check (Express / Next.js Edge)
```ts
// Express / Fetch middleware helper
export function hasGpcHeader(headers: Headers | Record<string, string | string[] | undefined>): boolean {
  const val =
    headers instanceof Headers ? headers.get('sec-gpc') : headers['sec-gpc'];
  return val === '1' || (Array.isArray(val) && val[0] === '1');
}
```

---

## 2. Equal-Weight Cookie Consent Banner (React / TSX)

### DON'T: Dark Pattern UI
- Big bright primary button for "Accept All" and tiny grey underlined link "manage preferences -> opt out".
- Pre-checked toggles for Analytics or Marketing.

### DO: Symmetric Layer-1 Controls + Off-by-Default Toggles
```tsx
// src/components/CookieConsentBanner.tsx
import React, { useEffect, useState } from 'react';
import {
  applyConsent,
  getDefaultCategories,
  isGpcActive,
  readConsentState,
} from '../lib/consent-manager';

export function CookieConsentBanner() {
  const [open, setOpen] = useState(false);
  const [showCustomize, setShowCustomize] = useState(false);
  const [prefs, setPrefs] = useState(() => {
    const defaults = getDefaultCategories();
    return {
      analytics: defaults.analytics,
      marketing: defaults.marketing,
      preferences: defaults.preferences,
    };
  });

  useEffect(() => {
    const existing = readConsentState();
    if (!existing) {
      if (isGpcActive()) {
        // Automatically enforce GPC without loading trackers
        void applyConsent(
          { analytics: false, marketing: false, preferences: false },
          'gpc_auto'
        );
      } else {
        setOpen(true);
      }
    }
  }, []);

  if (!open) {
    return (
      <button
        type="button"
        onClick={() => setOpen(true)}
        className="text-xs underline text-slate-600 hover:text-slate-900"
      >
        Cookie & Privacy Settings
      </button>
    );
  }

  return (
    <aside
      role="dialog"
      aria-modal="false"
      aria-label="Cookie and Privacy Preferences"
      className="fixed bottom-4 left-4 right-4 z-50 mx-auto max-w-2xl rounded-xl border border-slate-300 bg-white p-5 shadow-xl"
    >
      <h2 className="text-base font-semibold text-slate-900">Your Privacy Choices</h2>
      <p className="mt-1 text-sm text-slate-600">
        We use strictly necessary cookies to keep this site working. With your permission, we also
        use analytics and marketing cookies. Non-essential cookies remain off unless you accept.
      </p>

      {showCustomize && (
        <div className="mt-4 space-y-2 border-t border-slate-200 pt-3 text-sm">
          <label className="flex items-center justify-between">
            <span>Strictly Necessary (Always Active)</span>
            <input type="checkbox" checked disabled />
          </label>
          <label className="flex items-center justify-between">
            <span>Analytics</span>
            <input
              type="checkbox"
              checked={prefs.analytics}
              onChange={(e) => setPrefs({ ...prefs, analytics: e.target.checked })}
            />
          </label>
          <label className="flex items-center justify-between">
            <span>Marketing & Personalization</span>
            <input
              type="checkbox"
              checked={prefs.marketing}
              onChange={(e) => setPrefs({ ...prefs, marketing: e.target.checked })}
            />
          </label>
          <label className="flex items-center justify-between">
            <span>Functional Preferences</span>
            <input
              type="checkbox"
              checked={prefs.preferences}
              onChange={(e) => setPrefs({ ...prefs, preferences: e.target.checked })}
            />
          </label>
        </div>
      )}

      <div className="mt-4 flex flex-wrap items-center gap-3">
        {/* Equal visual weight: identical padding, font size, border, and contrast */}
        <button
          type="button"
          onClick={async () => {
            await applyConsent(
              { analytics: false, marketing: false, preferences: false },
              'banner_reject_all'
            );
            setOpen(false);
          }}
          className="flex-1 rounded-lg border border-slate-900 bg-white px-4 py-2.5 text-sm font-semibold text-slate-900 hover:bg-slate-100"
        >
          Reject All
        </button>

        <button
          type="button"
          onClick={async () => {
            await applyConsent(
              { analytics: true, marketing: true, preferences: true },
              'banner_accept_all'
            );
            setOpen(false);
          }}
          className="flex-1 rounded-lg border border-slate-900 bg-slate-900 px-4 py-2.5 text-sm font-semibold text-white hover:bg-slate-800"
        >
          Accept All
        </button>

        {showCustomize ? (
          <button
            type="button"
            onClick={async () => {
              await applyConsent(prefs, 'preferences_save');
              setOpen(false);
            }}
            className="rounded-lg border border-slate-400 px-4 py-2.5 text-sm font-medium text-slate-800 hover:bg-slate-50"
          >
            Save Preferences
          </button>
        ) : (
          <button
            type="button"
            onClick={() => setShowCustomize(true)}
            className="rounded-lg border border-slate-400 px-4 py-2.5 text-sm font-medium text-slate-800 hover:bg-slate-50"
          >
            Customize
          </button>
        )}
      </div>
    </aside>
  );
}
```

---

## 2B. Signup Clickwrap, Unbundled Consent & Purpose-Limitation Guard

### DON'T: Bundled or Pre-Checked Consent
```tsx
// VIOLATION: Pre-checked marketing box & bundles Terms with Marketing/AI training
<input type="checkbox" defaultChecked />
<span>By signing up you agree to Terms, Privacy Policy, marketing emails, and AI training.</span>
```

### DO: Separate Unchecked Clickwrap + Server-Side Versioned Recording
```tsx
// src/components/SignupConsentFields.tsx
import React from 'react';

interface SignupConsentFieldsProps {
  acceptedTerms: boolean;
  onAcceptedTermsChange: (checked: boolean) => void;
  marketingOptIn: boolean;
  onMarketingOptInChange: (checked: boolean) => void;
}

export function SignupConsentFields({
  acceptedTerms,
  onAcceptedTermsChange,
  marketingOptIn,
  onMarketingOptInChange,
}: SignupConsentFieldsProps) {
  return (
    <div className="space-y-3 text-sm text-slate-700">
      {/* Required clickwrap: protects developer & establishes informed user agreement */}
      <label className="flex items-start gap-2">
        <input
          type="checkbox"
          required
          checked={acceptedTerms}
          onChange={(e) => onAcceptedTermsChange(e.target.checked)}
          className="mt-1"
        />
        <span>
          I agree to the{' '}
          <a href="/terms" target="_blank" rel="noopener noreferrer" className="underline">
            Terms of Service
          </a>{' '}
          and acknowledge the{' '}
          <a href="/privacy" target="_blank" rel="noopener noreferrer" className="underline">
            Privacy Policy
          </a>
          . <span className="text-red-600">*</span>
        </span>
      </label>

      {/* Strictly unbundled optional consent: NEVER required for registration */}
      <label className="flex items-start gap-2">
        <input
          type="checkbox"
          checked={marketingOptIn}
          onChange={(e) => onMarketingOptInChange(e.target.checked)}
          className="mt-1"
        />
        <span>
          (Optional) Send me product updates and promotional offers. You can withdraw consent at
          any time in Account Settings.
        </span>
      </label>
    </div>
  );
}
```

### Server-Side Signup Validation & Purpose-Limitation Guard (TypeScript)
```ts
// src/api/auth/signup-consent.ts
import type { Request, Response } from 'express';

const CURRENT_TERMS_VERSION = '2026-01';
const CURRENT_PRIVACY_VERSION = '2026-01';

export async function recordSignupConsent(req: Request, res: Response, userId: string) {
  const { acceptedTerms, marketingOptIn } = req.body ?? {};
  if (acceptedTerms !== true) {
    return res.status(400).json({ error: 'Terms of Service acceptance is required' });
  }

  // Persist versioned legal agreement proof on user record
  await db.query(
    `UPDATE users
       SET terms_version = $1,
           privacy_version = $2,
           terms_accepted_at = NOW()
     WHERE id = $3`,
    [CURRENT_TERMS_VERSION, CURRENT_PRIVACY_VERSION, userId]
  );

  // Persist optional secondary-purpose consent in append-only ledger
  await db.query(
    `INSERT INTO consent_records
      (user_id, anonymous_id, policy_version, categories, method, gpc_signal, ip_hmac, user_agent)
     VALUES ($1, $2, $3, $4::jsonb, 'signup_form', $5, $6, $7)`,
    [
      userId,
      userId,
      CURRENT_PRIVACY_VERSION,
      JSON.stringify({
        necessary: true,
        marketing_email: Boolean(marketingOptIn),
        ai_training: false,
      }),
      req.headers['sec-gpc'] === '1',
      hashClientIp(req.ip ?? 'unknown'),
      String(req.headers['user-agent'] ?? 'unknown').slice(0, 512),
    ]
  );
}

// Purpose-limitation gate: MUST pass before using user data for secondary purposes
export async function assertPurposeConsent(
  userId: string,
  purpose: 'marketing_email' | 'ai_training'
): Promise<boolean> {
  const { rows } = await db.query(
    `SELECT categories
       FROM consent_records
      WHERE user_id = $1
      ORDER BY recorded_at DESC
      LIMIT 1`,
    [userId]
  );
  if (!rows[0]) return false;
  return Boolean(rows[0].categories?.[purpose]);
}
```

---

## 3. Verifiable Consent Audit Log (PostgreSQL + Node/TypeScript)

### Schema (Append-Only Ledger)
```sql
CREATE TABLE IF NOT EXISTS consent_records (
  consent_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id        UUID NULL,              -- Nullable for anonymous pre-login visitors
  anonymous_id   TEXT NOT NULL,
  policy_version TEXT NOT NULL,
  categories     JSONB NOT NULL,         -- e.g. {"necessary":true,"analytics":false,"marketing":false}
  method         TEXT NOT NULL,          -- banner_accept_all | banner_reject_all | preferences_save | gpc_auto
  gpc_signal     BOOLEAN NOT NULL DEFAULT FALSE,
  ip_hmac        TEXT NOT NULL,          -- Keyed HMAC-SHA256 of IP; never raw IP
  user_agent     TEXT NOT NULL,
  recorded_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_consent_records_user_time ON consent_records (user_id, recorded_at DESC);
CREATE INDEX idx_consent_records_anon_time ON consent_records (anonymous_id, recorded_at DESC);
```

### Server Handler with Keyed HMAC IP Hashing
```ts
// src/api/privacy/consent.ts
import crypto from 'node:crypto';
import type { Request, Response } from 'express';

function hashClientIp(ip: string): string {
  const secret = process.env.CONSENT_IP_HMAC_SECRET;
  if (!secret || secret.length < 32) {
    throw new Error('CONSENT_IP_HMAC_SECRET must be at least 32 characters');
  }
  return crypto.createHmac('sha256', secret).update(ip.trim()).digest('hex');
}

export async function postConsentRecord(req: Request, res: Response) {
  const { policyVersion, categories, method, gpcSignal } = req.body ?? {};
  if (!policyVersion || typeof categories !== 'object' || !method) {
    return res.status(400).json({ error: 'Invalid consent payload' });
  }

  const clientIp =
    (req.headers['x-forwarded-for'] as string | undefined)?.split(',')[0]?.trim() ||
    req.socket.remoteAddress ||
    'unknown';

  const gpcHeader = req.headers['sec-gpc'] === '1';
  const effectiveGpc = Boolean(gpcSignal || gpcHeader);

  const normalizedCategories = {
    necessary: true,
    analytics: Boolean(categories.analytics),
    marketing: effectiveGpc ? false : Boolean(categories.marketing),
    preferences: Boolean(categories.preferences),
  };

  const record = await db.query(
    `INSERT INTO consent_records
      (user_id, anonymous_id, policy_version, categories, method, gpc_signal, ip_hmac, user_agent)
     VALUES ($1, $2, $3, $4::jsonb, $5, $6, $7, $8)
     RETURNING consent_id, recorded_at`,
    [
      req.user?.id ?? null,
      req.cookies?.anon_id ?? crypto.randomUUID(),
      String(policyVersion),
      JSON.stringify(normalizedCategories),
      String(method),
      effectiveGpc,
      hashClientIp(clientIp),
      String(req.headers['user-agent'] ?? 'unknown').slice(0, 512),
    ]
  );

  return res.status(201).json({
    consentId: record.rows[0].consent_id,
    recordedAt: record.rows[0].recorded_at,
    gpcEnforced: effectiveGpc,
  });
}
```

---

## 4. Cascade Account & Data Deletion (SQL + TypeScript)

### DON'T: Soft-Delete Only or Broken Foreign Keys
```sql
-- VIOLATION: Keeps user PII indefinitely when only setting deleted_at = NOW()
UPDATE users SET deleted_at = NOW() WHERE id = $1;
```

### DO: Hard-Delete PII with Anonymized Financial Record Retention
```sql
CREATE TABLE users (
  id         UUID PRIMARY KEY,
  email      TEXT UNIQUE NOT NULL,
  full_name  TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- User-owned content deletes automatically with the user
CREATE TABLE user_profiles (
  user_id    UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  avatar_key TEXT,
  bio        TEXT
);

CREATE TABLE user_oauth_tokens (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider      TEXT NOT NULL, -- 'apple', 'google', etc.
  refresh_token TEXT NOT NULL
);

-- Financial/tax invoices required by accounting law: decouple PII via SET NULL
CREATE TABLE invoices (
  id                UUID PRIMARY KEY,
  user_id           UUID NULL REFERENCES users(id) ON DELETE SET NULL,
  amount_cents      INTEGER NOT NULL,
  currency          TEXT NOT NULL,
  tax_country       TEXT NOT NULL,
  issued_at         TIMESTAMPTZ NOT NULL
  -- Store NO email, name, or street address on the retained accounting row
);
```

### Idempotent Deletion Orchestrator (Including Sign in with Apple Revocation)
```ts
// src/services/account-deletion.ts
import crypto from 'node:crypto';

interface DeletionContext {
  userId: string;
  stripeCustomerId?: string | null;
  appleRefreshToken?: string | null;
  storageKeys: string[];
}

async function revokeSignInWithApple(refreshToken: string): Promise<void> {
  const params = new URLSearchParams({
    client_id: process.env.APPLE_CLIENT_ID!,
    client_secret: process.env.APPLE_CLIENT_SECRET_JWT!,
    token: refreshToken,
    token_type_hint: 'refresh_token',
  });

  const resp = await fetch('https://appleid.apple.com/auth/revoke', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: params.toString(),
  });

  if (!resp.ok) {
    throw new Error(`Apple token revocation failed with status ${resp.status}`);
  }
}

export async function deleteUserAccount(ctx: DeletionContext): Promise<{ receiptId: string }> {
  // 1. Revoke Sign in with Apple / OAuth tokens (required by Apple Guideline 5.1.1(v))
  if (ctx.appleRefreshToken) {
    await revokeSignInWithApple(ctx.appleRefreshToken);
  }

  // 2. Delete third-party processor profiles (idempotent)
  if (ctx.stripeCustomerId) {
    await stripe.customers.del(ctx.stripeCustomerId).catch((err) => {
      if (err?.statusCode !== 404) throw err;
    });
  }

  // 3. Delete uploaded objects from S3/GCS/R2
  if (ctx.storageKeys.length > 0) {
    await objectStorage.deleteObjects(ctx.storageKeys);
  }

  // 4. Transactional DB cascade + session invalidation
  await db.transaction(async (tx) => {
    await tx.query('DELETE FROM sessions WHERE user_id = $1', [ctx.userId]);
    // Invoices have ON DELETE SET NULL; profiles/tokens have ON DELETE CASCADE
    await tx.query('DELETE FROM users WHERE id = $1', [ctx.userId]);
  });

  // 5. Delete from external Auth provider (Supabase/Auth0/Clerk/Firebase) if applicable
  await authAdmin.deleteUser(ctx.userId);

  // 6. Emit PII-free audit receipt (never log email/name)
  const receiptId = crypto.randomUUID();
  await db.query(
    'INSERT INTO deletion_receipts (receipt_id, subject_hash, completed_at) VALUES ($1, $2, NOW())',
    [receiptId, crypto.createHash('sha256').update(ctx.userId).digest('hex')]
  );

  return { receiptId };
}
```

---

## 5. PII-Safe Logging (Node.js / Pino + Regex Sanitizer)

### DON'T: Raw Request or Error Dumping
```ts
// VIOLATION: Leaks passwords, JWTs, emails, and national IDs to log aggregators
logger.info({ body: req.body, headers: req.headers, user }, 'Signup failed');
```

### DO: Structured Pino Redaction + Pattern Scrubber
```ts
// src/lib/logger.ts
import pino from 'pino';

const PII_PATTERNS: Array<[RegExp, string]> = [
  [/\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\b/gi, '[REDACTED_EMAIL]'],
  [/Bearer\s+[A-Za-z0-9\-._~+/]+=*/gi, 'Bearer [REDACTED_TOKEN]'],
  [/\b(?:sk|pk)_(?:live|test)_[A-Za-z0-9]{16,}\b/g, '[REDACTED_API_KEY]'],
  [/\b(?:\d[ -]*?){13,19}\b/g, '[REDACTED_CARD]'],
  [/\b\d{3}-\d{2}-\d{4}\b/g, '[REDACTED_TAX_ID]'],
  [/\+\d{1,3}[ -]?\(?\d{2,4}\)?(?:[ -]?\d{3,4}){2}\b/g, '[REDACTED_PHONE]'],
  [/\b(?:\d{1,3}\.){3}\d{1,3}\b/g, '[REDACTED_IP]'],
];
// Add jurisdiction-specific national ID regexes (e.g., SSN/SIN/CPF/NIN) if your service collects them.

export function redactString(input: string): string {
  let out = input;
  for (const [pattern, replacement] of PII_PATTERNS) {
    out = out.replace(pattern, replacement);
  }
  return out;
}

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.cookie',
      'req.body.password',
      'req.body.token',
      'req.body.nationalId',
      'req.body.citizenId',
      'req.body.creditCard',
      '*.email',
      '*.phone',
      '*.ip',
    ],
    censor: '[REDACTED]',
  },
  hooks: {
    logMethod(args, method) {
      const sanitized = args.map((arg) => (typeof arg === 'string' ? redactString(arg) : arg));
      return method.apply(this, sanitized as Parameters<typeof method>);
    },
  },
});
```

---

## 6. DSAR Data Portability Export (GDPR Art. 20 / LGPD Art. 18 / CCPA / APAC)

```ts
// src/api/privacy/export.ts
export async function exportUserData(userId: string) {
  const [userRow, profileRow, orders, consents] = await Promise.all([
    db.query('SELECT id, email, full_name, created_at FROM users WHERE id = $1', [userId]),
    db.query('SELECT bio, locale, updated_at FROM user_profiles WHERE user_id = $1', [userId]),
    db.query('SELECT id, amount_cents, currency, issued_at FROM invoices WHERE user_id = $1', [userId]),
    db.query(
      'SELECT consent_id, policy_version, categories, method, gpc_signal, recorded_at FROM consent_records WHERE user_id = $1 ORDER BY recorded_at DESC',
      [userId]
    ),
  ]);

  // Never include password_hash, mfa_secret, internal fraud scores, or ip_hmac
  return {
    exportedAt: new Date().toISOString(),
    account: userRow.rows[0] ?? null,
    profile: profileRow.rows[0] ?? null,
    invoices: orders.rows,
    consentHistory: consents.rows,
  };
}
```
