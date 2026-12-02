# Bug & Iteration Log — Notary Copilot

**Repository:** `saranganet/notary-copilot`  
**Stack:** React 19 + TypeScript 6 + Vite 8 + IndexedDB + Optional Firebase Sync  
**Scope:** Chronological record of releases, bug fixes, security hardening, UI/print adjustments, and known architectural caveats derived from Git history (`ba266f4` → `40c17fe`).

---

## 1. Release & Iteration Timeline

| Date | Commit | Category | Summary & Affected Files |
| :--- | :--- | :--- | :--- |
| **2026-09-10** | `ba266f4` | Initial Release | Launched **Digital Notary Desk** for Adv. Nileema Saranga with SecuGen WebAPI biometric capture, Webcam & Signature capture modals, statutory Form XV Register, A4 Certificate view, and bilingual/multilingual support (`src/App.tsx`, `src/components/desk/NotaryDesk.tsx`, `src/components/register/FormXVRegister.tsx`, `src/components/certificate/NotaryCertificate.tsx`, `src/services/secugenService.ts`, `src/services/storageService.ts`, `src/i18n/translations.ts`). |
| **2026-09-10** | `b872dab` | Diagnostics | Improved SecuGen hardware detection diagnostics to differentiate macOS vs. Windows environments (`src/components/capture/FingerprintModal.tsx`, `src/services/secugenService.ts`). |
| **2026-09-10** | `5e828bc` | Bugfix | Fixed SecuGen WebAPI integration to match official SecuGen Demo 1 (`https://localhost:8443/SGIFPCapture`, `POST`, `XMLHttpRequest` with `application/x-www-form-urlencoded`) (`src/services/secugenService.ts`, `src/components/capture/FingerprintModal.tsx`). |
| **2026-09-29** | `c513b88` | Feature | Added chamber authentication (`NotaryLogin.tsx`), rich legal document editor (`NotaryDocumentEditor.tsx`), custom branding (`NotaryLogo.tsx`, `public/notary-logo.svg`, `public/favicon.svg`), expanded affidavit/deed templates (`templateService.ts`), and chamber profile settings (`NotarySettings.tsx`). |
| **2026-10-08** | `3dda218` | Feature | Added multi-notary chamber architecture (`src/config/authorizedAccounts.ts`), statutory QR verification (`src/services/qrVerificationService.ts`), public verification portal (`src/components/verify/PublicVerificationPage.tsx`), and bidirectional Kruti Dev 010 ↔ Unicode Devanagari support (`src/services/krutiDevService.ts`, `public/fonts/KrutiDev010.*`). |
| **2026-10-08** | `6ea1eb7` | Config | Enabled `server.host: true` in `vite.config.ts` so mobile devices on the local network can open dev QR verification links. |
| **2026-10-19** | `4a6cd5f` | Feature / Scale | Added high-capacity `IndexedDbService` (`src/services/indexedDbService.ts`) to prevent `localStorage` quota crashes, optional Firebase Firestore & Cloud Storage sync (`src/services/firebaseSyncService.ts`), Super Admin Console (`src/components/admin/AdminChamberConsole.tsx`), certificate confirmation modal, and Sample Preview mode. |
| **2026-10-19** | `cc932e0` | Bugfix | Compacted QR verification URL payload and switched to lower-density QR settings (`errorCorrectionLevel: 'L'`) plus a QR Zoom modal to fix smartphone camera scanning failures (`src/services/qrVerificationService.ts`, `src/components/certificate/NotaryCertificate.tsx`, `src/components/verify/PublicVerifyModal.tsx`). |
| **2026-10-21** | `eb82e31` | Security | Added `.env.example` template for Firebase keys and secured `.env` in `.gitignore`. |
| **2026-10-21** | `c00515c` | Bugfix / UI | Standardized terminology from `"Book No"` to `"Reg No"` across desk, certificates, Form XV register, translations, and document templates (`NotaryCertificate.tsx`, `NotaryDesk.tsx`, `FormXVRegister.tsx`, `translations.ts`, `templateService.ts`). |
| **2026-10-24** | `cb9169e` | Security / UI | Removed exposed pre-configured chamber account list from `NotaryLogin.tsx` and updated authorized chamber details in `src/config/authorizedAccounts.ts`. |
| **2026-10-24** | `51b3c98` | Security / UI | Removed authorized notary logins and access control sections from `NotarySettings.tsx` and pruned corresponding helpers in `storageService.ts`. |
| **2026-10-24** | `a916c1c` | Styling | Split academic qualifications and `"Notary Public"` title onto separate lines in the certificate header (`NotaryCertificate.tsx`). |
| **2026-10-24** | `a6b7988` | Styling | Adjusted qualification layout (`B.L.S, LL.B`) to sit right-aligned directly underneath the advocate's surname (`NotaryCertificate.tsx`). |
| **2026-11-01** | `a2dbb21` | Config | Onboarded authorized chamber account `adv.rokade` in `src/config/authorizedAccounts.ts`. |
| **2026-11-01** | `40c17fe` | Config | Updated `adv.rokade` profile fields (`Adv. Bhagwan Anant Rokade`, `Thane District`, and full Vangani East office address) in `src/config/authorizedAccounts.ts`. |

---

## 2. Resolved Bugs & Root Causes

### 2.1 SecuGen USB Scanner Communication Failure (`b872dab`, `5e828bc`)
- **Symptom:** Browser failed to trigger or receive fingerprint captures from the local SecuGen WebAPI service.
- **Root Cause:** Endpoint port and request method/transport did not match the official SecuGen WebAPI Demo 1 contract, and users on macOS vs. Windows lacked clear diagnostic feedback.
- **Fix:** Updated `SecuGenService.callSecuGenNativeCapture` (`src/services/secugenService.ts`) to send `POST` requests via `XMLHttpRequest` (with `fetch` fallback) using `application/x-www-form-urlencoded` parameters to `https://localhost:8443/SGIFPCapture` (and fallback candidate ports `8443`/`8000`), paired with OS-aware error diagnostics in `FingerprintModal.tsx`.

### 2.2 `localStorage` `QuotaExceededError` on Biometric Assets (`4a6cd5f`)
- **Symptom:** Storing multiple notarial acts containing high-resolution 500 DPI SecuGen BMP fingerprints, webcam photos, and digital signatures risked exceeding the browser's ~5 MB `localStorage` limit.
- **Root Cause:** All acts and embedded base64 media were persisted synchronously in `localStorage`.
- **Fix:** Introduced `indexedDbService.ts` (`notary_copilot_indexed_db`) with dedicated object stores (`acts`, `accounts`, `drafts`, `profiles`, `audit`, `settings`) and caught `localStorage` quota errors gracefully in `StorageService.saveActs`. Added optional Firebase Cloud Storage offload (`firebaseSyncService.ts`) for `photo`, `fingerprint`, and `signature` assets.

### 2.3 Smartphone Cameras Failing to Scan Certificate QR Codes (`cc932e0`)
- **Symptom:** Printed/on-screen QR codes were too dense for quick mobile camera focus.
- **Root Cause:** Full verbose JSON keys and URL encoding inflated the QR code matrix.
- **Fix:** Updated `QrVerificationService.generateVerificationUrl` to serialize a compact single-letter key schema (`s`, `t`, `d`, `dt`, `b`, `pg`, `n`, `r`, `a`, `f`, `p`) encoded in URL-safe base64 (`?verify=...&v=...`), configured QR generation with `errorCorrectionLevel: 'L'`, `margin: 2`, `width: 500`, and added an interactive QR Zoom modal in `NotaryCertificate.tsx`.

### 2.4 Statutory Field Naming Inconsistency (`c00515c`)
- **Symptom:** UI displayed `"Book No"` where notary chamber workflow expected `"Reg No"`.
- **Fix:** Replaced labels across `NotaryDesk.tsx`, `NotaryCertificate.tsx`, `FormXVRegister.tsx`, `translations.ts`, and `templateService.ts`.

### 2.5 Credential & Chamber List Exposure in Public UI (`cb9169e`, `51b3c98`)
- **Symptom:** Configured chamber login details and access controls were visible directly inside `NotaryLogin.tsx` and `NotarySettings.tsx`.
- **Fix:** Removed hardcoded credential previews from the login screen and removed login/access management tables from chamber settings, isolating admin management to `AdminChamberConsole.tsx` (accessible only to `role: 'admin'`).

### 2.6 Certificate Header Qualification Alignment (`a916c1c`, `a6b7988`)
- **Symptom:** Academic degrees and `"Notary Public"` title crowded onto a single line or misaligned relative to the notary name.
- **Fix:** Split degrees and `"Notary Public"` onto separate lines and aligned qualifications cleanly under the advocate's surname in `NotaryCertificate.tsx`.

---

## 3. Known Architectural Caveats & Open Risks

1. **Client-Side Credential Storage & Caching Lag**
   - **Location:** `src/config/authorizedAccounts.ts`, `src/services/storageService.ts`
   - **Detail:** Authorized accounts (`username`, `password`, `role`, `profile`) are compiled directly into the frontend Vite bundle and synced into `localStorage` (`notary_accounts_v2`).
   - **Impact:**
     - Newly pushed account changes require Vercel (or hosting) to finish rebuilding **and** the browser to hard-refresh (`Cmd+Shift+R` / `Ctrl+Shift+R`) before new credentials are recognized (otherwise `Invalid credentials` appears against the stale JS bundle).
     - Plaintext passwords in client-side bundles are visible to anyone inspecting compiled JS; migrating authentication to Firebase Auth or a backend API is recommended for stricter production security.
2. **Large Single-Chunk Production Bundle**
   - **Observed in `npm run build`:** `dist/assets/index-*.js` is ~1,046 kB (~301 kB gzipped), triggering Vite's >500 kB chunk warning.
   - **Recommendation:** Use dynamic `import()` code-splitting for heavy modules (`AdminChamberConsole`, `NotaryDocumentEditor`, `firebase/*`, `krutiDevService`).
3. **Dev LAN IP Assumption in Localhost QR Generation**
   - **Location:** `src/services/qrVerificationService.ts` (lines 23–25)
   - **Detail:** When `window.location.origin` contains `localhost` or `127.0.0.1`, it rewrites the host to a hardcoded `192.168.0.102` for local mobile testing. In production deployments (e.g., `notary-copilot.vercel.app`), `window.location.origin` is used as-is.

