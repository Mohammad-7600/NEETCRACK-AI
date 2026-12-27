# OWASP Top 10 Security Audit & Hardening Report — NEETCrack AI

## Summary of Audited Controls & Fixes Applied

| OWASP Category | Finding Before Hardening | Remediation Implemented |
| :--- | :--- | :--- |
| **A01: Broken Access Control** | Firestore setup referenced open test rules. | Provided schema-validated Firestore Rules below (enforces integer bounds `0..720`, string lengths, and blocks deletes). |
| **A02: Cryptographic Failures** | Gemini & Firebase API keys persisted in `localStorage` indefinitely. | Moved all API keys and Firebase IDs to `sessionStorage` (auto-cleared on tab close) and stripped them from JSON exports. |
| **A03: Injection (DOM XSS)** | Leaderboard display names & class values from external Firestore docs were interpolated into `innerHTML`. | Added `escapeHtml()` sanitization across all rendered user/external strings and strict input length caps (`maxlength`). |
| **A04: Insecure Design** | No client-side cooldown on Gemini API calls; unbounded text inputs. | Added 2-second rate-limit cooldown on live AI calls and strict `maxlength` caps on all inputs. |
| **A05: Security Misconfiguration** | Missing strict referrer policy. | Added `<meta name="referrer" content="strict-origin-when-cross-origin">` and HTTPS-only external calls. |
| **A08: Software & Data Integrity** | JSON progress import spread raw parsed objects into `state` (risk of corrupt types / prototype keys). | Implemented `sanitizeImportedState()` allowlist schema validator + 512 KB file size cap. |

## Recommended Production Firestore Rules (`neet_leaderboard`)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /neet_leaderboard/{docId} {
      allow read: if true;
      allow create, update: if request.resource.data.keys().hasOnly(['name', 'cls', 'xp', 'score'])
        && request.resource.data.name is string
        && request.resource.data.name.size() >= 1 && request.resource.data.name.size() <= 40
        && request.resource.data.cls in ['11', '12', 'both']
        && request.resource.data.xp is int && request.resource.data.xp >= 0 && request.resource.data.xp <= 100000
        && request.resource.data.score is int && request.resource.data.score >= 0 && request.resource.data.score <= 720;
      allow delete: if false;
    }
  }
}
```

## Recommended HTTP Security Headers (For Netlify / Cloudflare `_headers`)

```text
/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), geolocation=(), microphone=(self)
```
