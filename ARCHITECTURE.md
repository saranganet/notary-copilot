# Architecture & Build Documentation — Notary Copilot

**Project Name:** `notary` (Digital Notary Copilot)  
**Repository:** `saranganet/notary-copilot`  
**Primary Domain:** Indian Notarial Practice Workstation (Notaries Act, 1952 — Form XV Register, Biometric Attestation, Statutory Certificates & QR Verification)

---

## System Architecture Diagram

```mermaid
flowchart TD
    User["Notary / Client Browser"] --> App["App.tsx (State Router)"]

    %% Top-level routing
    App -->|"?verify=...&v=..."| VerifyPage["PublicVerificationPage"]
    App -->|"!currentUser"| Login["NotaryLogin"]
    App -->|"Authenticated"| Workspace["Workstation (Navbar + Tabs)"]

    %% Workspace modules
    subgraph UI["Workstation Modules"]
        Workspace --> Desk["NotaryDesk"]
        Workspace --> Cert["NotaryCertificate"]
        Workspace --> Reg["FormXVRegister"]
        Workspace --> Drafter["AffidavitDrafter & NotaryDocumentEditor"]
        Workspace --> Settings["NotarySettings"]
        Workspace --> Admin["AdminChamberConsole (Admin Role)"]
    end

    %% Capture & Hardware
    subgraph Hardware["Capture & Local Hardware"]
        Desk --> CamModal["WebcamModal (Browser MediaDevices)"]
        Desk --> SigModal["SignatureModal (HTML5 Canvas)"]
        Desk --> BioModal["FingerprintModal"]
        BioModal --> SecuGenSvc["SecuGenService"]
        SecuGenSvc -->|"POST /SGIFPCapture (Port 8443 / 8000)"| SecuGenHW["SecuGen USB WebAPI Service"]
    end

    %% Domain Services
    subgraph Services["Application Services"]
        Cert --> QrSvc["QrVerificationService"]
        VerifyPage --> QrSvc
        Drafter --> TplSvc["TemplateService & KrutiDevService"]
        Login --> StoreSvc["StorageService"]
        Desk --> StoreSvc
        Reg --> StoreSvc
        Settings --> StoreSvc
        Admin --> StoreSvc
        AuthCfg["authorizedAccounts.ts"] --> StoreSvc
    end

    %% Storage & Cloud Sync
    subgraph Persistence["3-Tier Persistence Layer"]
        StoreSvc -->|"Sync State & Chamber Keys"| LS["Browser localStorage"]
        StoreSvc -->|"High-Capacity Assets & Records"| IDB["IndexedDbService (notary_copilot_indexed_db)"]
        StoreSvc -->|"Optional Cloud Backup"| FBSvc["FirebaseSyncService"]
        FBSvc --> Firestore["Cloud Firestore (acts, accounts)"]
        FBSvc --> FBStorage["Firebase Storage (photos, fingerprints, signatures)"]
    end
```

---

## Sequence Diagram — Attestation, Biometrics & QR Verification

```mermaid
sequenceDiagram
    autonumber
    actor Notary as Notary Public
    participant UI as NotaryDesk & NotaryCertificate
    participant SecuGen as SecuGenService & Port 8443
    participant Storage as StorageService
    participant IDB as IndexedDbService
    participant Cloud as FirebaseSyncService
    participant QR as QrVerificationService
    actor Verifier as Public Verifier

    Note over Notary,Storage: 1. Chamber Authentication
    Notary->>UI: Enter username and password (NotaryLogin)
    UI->>Storage: authenticate(username, password)
    Storage-->>UI: NotaryAccount + NotaryProfile

    Note over Notary,SecuGen: 2. Party & Biometric Capture
    Notary->>UI: Enter party details, photo, and signature
    Notary->>UI: Click Scan Thumb (FingerprintModal)
    UI->>SecuGen: callSecuGenNativeCapture()
    SecuGen->>SecuGen: POST https://localhost:8443/SGIFPCapture
    SecuGen-->>UI: imageBmpBase64 + isoTemplateBase64 + qualityScore

    Note over UI,Cloud: 3. Multi-Tier Persistence
    Notary->>UI: Save Notarial Act
    UI->>Storage: saveAct(act, profile)
    Storage->>Storage: Write localStorage (notary_acts_db_v3_regNo)
    Storage->>IDB: put(acts, actWithChamberUsername)
    opt Firebase Configured
        Storage->>Cloud: syncActToCloud(act, chamberUsername)
    end

    Note over UI,Verifier: 4. Certificate QR & Public Verification
    UI->>QR: generateVerificationUrl(act, profile)
    QR-->>UI: URL (?verify=serialNo&v=base64urlPayload)
    UI->>QR: generateQrCode(url)
    QR-->>UI: QR Data URL rendered on A4 Certificate
    Verifier->>UI: Scan QR Code -> App.tsx reads ?verify & ?v
    UI->>Storage: findActAcrossChambers(serialNo)
    alt Act found locally
        Storage-->>UI: Matching act + profile
    else External device / offline scan
        UI->>QR: decodePayload(v)
        QR-->>UI: Decoded evidentiary act + profile
    end
    UI-->>Verifier: Render PublicVerificationPage
```

---

## Use Case Diagram — Actors & System Capabilities

```mermaid
flowchart LR
    %% Actors
    Notary["Actor: Advocate / Notary Public"]
    Admin["Actor: Master Administrator"]
    Verifier["Actor: Public Verifier / Citizen"]
    Scanner["External System: SecuGen USB WebAPI"]

    subgraph System["Notary Copilot System"]
        UC1(["Sign In to Chamber"])
        UC2(["Request Portal Access"])
        UC3(["Create Notarial Act and Assign Serial No"])
        UC4(["Capture Client Photo and Signature"])
        UC5(["Capture 500 DPI Thumbprint"])
        UC6(["Generate and Print A4 Certificate with QR"])
        UC7(["Maintain and Export Form XV Register"])
        UC8(["Draft Legal Docs - KrutiDev and Unicode"])
        UC9(["Manage Chamber Profile and JSON Backup"])
        UC10(["Scan QR and Verify Certificate"])
        UC11(["Manage Chambers, Cloud Sync and Data Wipe"])
    end

    Notary --> UC1
    Notary --> UC2
    Notary --> UC3
    Notary --> UC4
    Notary --> UC5
    Notary --> UC6
    Notary --> UC7
    Notary --> UC8
    Notary --> UC9

    Admin -->|"Inherits Notary Capabilities"| Notary
    Admin --> UC11

    UC5 --> Scanner
    Verifier --> UC10
    UC6 -.->|"Enables"| UC10
```

---

## 1. Tech Stack & Dependencies

Defined in [`package.json`](file:///Users/sohamsaranga/Desktop/notary-copilot-v2/notary-copilot/package.json):

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **UI Framework** | React + React DOM | `^19.2.8` | Component-based SPA workstation |
| **Language** | TypeScript | `~6.0.2` | Strict typing (`tsconfig.json`, `tsconfig.app.json`) |
| **Build Tool** | Vite + `@vitejs/plugin-react` | `^8.2.2` / `^6.1.0` | Dev server & production bundler |
| **Icons** | `lucide-react` | `^1.44.0` | UI iconography |
| **QR Generation** | `qrcode` | `^1.5.4` | Client-side Data URL QR rendering |
| **Cloud Backend (Optional)** | `firebase` | `^13.0.0` | Firestore sync & Cloud Storage asset uploads |
| **Linter** | `oxlint` | `^1.79.0` | Fast static linting (`.oxlintrc.json`) |

---

## 2. Directory & Module Structure

```text
notary-copilot/
├── public/
│   ├── fonts/KrutiDev010.{ttf,woff2}   # Legacy Hindi/Marathi court font
│   ├── notary-logo.svg / notary-seal.svg / favicon.svg
├── src/
│   ├── main.tsx                        # React root mount
│   ├── App.tsx                         # Top-level routing (QR Verify / Login / Workspace)
│   ├── index.css / App.css             # Global & A4 print stylesheet rules
│   ├── types/notary.ts                 # Domain models (NotarialAct, Party, NotaryAccount, etc.)
│   ├── config/authorizedAccounts.ts    # Pre-configured chamber accounts & profiles
│   ├── i18n/translations.ts            # English ('en'), Marathi ('mr'), Hindi ('hi') strings
│   ├── services/
│   │   ├── storageService.ts           # Chamber-scoped state, auth, OTP, audit & backup engine
│   │   ├── indexedDbService.ts         # Unbounded local IndexedDB engine
│   │   ├── firebaseSyncService.ts      # Optional Firebase Firestore & Storage sync
│   │   ├── secugenService.ts           # SecuGen USB WebAPI hardware integration
│   │   ├── qrVerificationService.ts    # Compact QR payload serializer & offline decoder
│   │   ├── krutiDevService.ts          # Bidirectional Kruti Dev 010 <-> Unicode Devanagari
│   │   └── templateService.ts          # Legal templates, Jurat & Verification clauses
│   └── components/
│       ├── auth/NotaryLogin.tsx        # Chamber sign-in & access request form
│       ├── layout/Navbar.tsx           # Top navigation, language toggle, admin/logout actions
│       ├── desk/NotaryDesk.tsx         # Daily attestation workbench & party entry form
│       ├── capture/
│       │   ├── FingerprintModal.tsx    # SecuGen 500 DPI thumb scan modal
│       │   ├── WebcamModal.tsx         # Client photo capture modal
│       │   └── SignatureModal.tsx      # Digital signature canvas modal
│       ├── certificate/NotaryCertificate.tsx  # Printable A4 certificate + QR Zoom modal
│       ├── register/FormXVRegister.tsx # Statutory 11-column Form XV Register + export
│       ├── templates/AffidavitDrafter.tsx     # Template-driven legal drafter
│       ├── editor/NotaryDocumentEditor.tsx    # Rich HTML/KrutiDev legal document editor
│       ├── profile/NotarySettings.tsx  # Chamber profile & backup import/export
│       ├── verify/
│       │   ├── PublicVerifyModal.tsx   # In-app verification lookup modal
│       │   └── PublicVerificationPage.tsx     # Public QR landing verification view
│       ├── admin/AdminChamberConsole.tsx      # Master admin chamber & cloud console
│       └── common/NotaryLogo.tsx       # Brand SVG logo component
├── .env.example                        # Firebase environment variable template
├── vite.config.ts                      # Vite config (server.host = true)
├── start-windows.bat                   # One-click Windows local launcher
└── WINDOWS_SETUP.md                    # Windows SecuGen WebAPI & workflow guide
```

---

## 3. Application Flow & State Architecture

`App.tsx` operates as a client-side state router without an external router library, prioritizing routes in three tiers:

1. **Public QR Verification Portal (`?verify=...` or `?token=...`)**
   - Checked on initial mount in `App.tsx`.
   - Resolution order:
     1. `StorageService.findActAcrossChambers(verifySerial)` (searches local chamber registers).
     2. `QrVerificationService.decodePayload(v)` (decodes compact base64url evidentiary data embedded directly in the QR URL so third-party phones verify offline/statelessly).
     3. Fallback check against currently loaded acts.
   - Renders `PublicVerificationPage`.
2. **Authentication Gate (`!currentUser`)**
   - Renders `NotaryLogin`.
   - Authenticates credentials via `StorageService.authenticate(username, password)` against `authorizedAccounts.ts` + locally persisted accounts (`notary_accounts_v2`).
   - Master admin (`role: 'admin'`) unlocks `AdminChamberConsole` in the main workspace.
3. **Authenticated Notary Workstation**
   - Active tab state switches between:
     - `desk` (`NotaryDesk`): Create/edit `NotarialAct`, capture party IDs, webcam photos, SecuGen fingerprints, and signatures; auto-increments serial numbers (`<INITIALS>-<YEAR>-<NNNN>`).
     - `certificate` (`NotaryCertificate`): Renders A4 printable certificate with Jurat clause, notary header, biometric tiles, and scannable QR code; falls back to an empty-state screen with a `Sample Preview` generator.
     - `register` (`FormXVRegister`): Displays Form XV statutory register scoped to the active chamber.
     - `drafter` (`AffidavitDrafter` / `NotaryDocumentEditor`): Drafts legal deeds/affidavits with stamp-paper margins and KrutiDev/Unicode Devanagari conversion.
     - `settings` (`NotarySettings`): Edits chamber `NotaryProfile` and imports/exports JSON backups.
     - `verify` (`PublicVerifyModal`): Opens verification modal for quick inspection.

---

## 4. Data Persistence & Multi-Chamber Isolation

Notary Copilot uses a **local-first, three-tier storage architecture**:

### Tier 1 — Browser `localStorage` (Fast Synchronous State)
Managed in `src/services/storageService.ts`:
- `notary_active_session_v1`: Active `NotaryProfile`
- `notary_active_account_v1`: Active `NotaryAccount`
- `notary_profile_v5`: Chamber settings profile
- `notary_accounts_v2`: Merged list of `AUTHORIZED_ACCOUNTS` + admin-created accounts
- `notary_acts_db_v3_<notaryKey>`: **Chamber-partitioned** `NotarialAct[]` (keyed by numeric registration number extracted from `regNo`, e.g., `15960`, `15874`, `52799`, or sanitized notary name)
- `notary_drafts_v1` / `notary_current_draft_v1`: Document editor drafts
- `notary_lang_v1`: UI language (`en` | `mr` | `hi`)
- `notary_access_requests_v2`, `notary_otp_sessions_v1`, `notary_auth_audit_v1`: Access requests, OTP sessions, and recent 100 auth audit entries

### Tier 2 — Browser `IndexedDB` (High-Capacity Local Storage)
Managed in `src/services/indexedDbService.ts` (`DB_NAME = 'notary_copilot_indexed_db'`, `DB_VERSION = 1`):
- Object stores: `acts` (indexed by `serialNo`, `chamberUsername`, `date`), `accounts`, `drafts`, `profiles` (keyed by `regNo`), `audit`, `settings`.
- Prevents `localStorage` `QuotaExceededError` crashes caused by large 500 DPI fingerprint BMPs and webcam base64 images.

### Tier 3 — Optional Firebase Cloud Sync
Managed in `src/services/firebaseSyncService.ts`:
- **Configuration precedence:** `VITE_FIREBASE_*` environment variables first; falls back to IndexedDB `settings` key `firebase_cloud_config_v1` (configurable at runtime via `AdminChamberConsole`).
- **Firestore Collections:** `acts` (tagged with `chamberUsername`), `accounts`.
- **Firebase Cloud Storage:** `chambers/<chamberUsername>/<assetType>s/<timestamp>_<fileName>` for `photo`, `fingerprint`, and `signature` data URLs.
- **Offline resilience:** If Firebase is unconfigured or unreachable, all operations continue locally without blocking.

---

## 5. Hardware & Specialized Integrations

### 5.1 SecuGen USB Biometric Scanner (`src/services/secugenService.ts`)
- Communicates with the locally installed **SecuGen WebAPI Service** (typically on Windows workstations).
- Primary endpoint: `POST https://localhost:8443/SGIFPCapture` via `XMLHttpRequest` (`application/x-www-form-urlencoded`: `Timeout`, `Quality`, `licstr`, `templateFormat=ISO`, `imageWSQRate=0.75`), with `fetch` fallback and candidate endpoints on ports `8443` and `8000`.
- Requires one-time browser TLS trust approval for `https://localhost:8443` / `https://localhost:8000` when served from an HTTPS origin.

### 5.2 Statutory QR Verification (`src/services/qrVerificationService.ts`)
- Encodes minimal act + chamber + masked party ID metadata into URL-safe Base64 (`?verify=<serialNo>&v=<payload>`).
- Uses `qrcode` (`errorCorrectionLevel: 'L'`, `margin: 2`, `width: 500`) to keep module size large enough for reliable smartphone scanning.

### 5.3 Kruti Dev 010 Converter (`src/services/krutiDevService.ts`)
- Pure TypeScript character/ligature mapping between legacy **Kruti Dev 010** court-typist encoding and **Unicode Devanagari**, backed by bundled fonts in `public/fonts/KrutiDev010.{ttf,woff2}`.

---

## 6. Build, Run & Deployment Guide

### Prerequisites
- Node.js (v18+ / v20+ LTS recommended) & npm

### Local Development
```bash
cd notary-copilot
npm install
npm run dev
```
- `vite.config.ts` sets `server.host: true`, exposing the dev server to both `http://localhost:5173` and the machine's LAN IP.
- On Windows, double-clicking `start-windows.bat` automates `npm install` (if `node_modules/` is absent), opens `http://localhost:5173/`, and starts `npm run dev`.

### Linting & Type-Check + Production Build
```bash
cd notary-copilot
npm run lint    # Runs oxlint
npm run build   # Runs `tsc -b && vite build` -> outputs static bundle to dist/
npm run preview # Serves dist/ locally for verification
```

### Environment Variables (Optional Firebase Sync)
Copy `.env.example` to `.env` in `notary-copilot/` and populate:
```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
```
*(In Vercel / Netlify deployments, add these same `VITE_FIREBASE_*` variables in the hosting dashboard.)*

### Static Hosting Deployment (Vercel / GitHub Integration)
- **Root Directory:** `notary-copilot`
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- Because `authorizedAccounts.ts` is compiled into the static JS bundle at build time, adding or editing chamber accounts requires a commit + push to `main`, waiting for Vercel to rebuild, and performing a hard browser refresh (`Cmd+Shift+R` / `Ctrl+Shift+R`).

