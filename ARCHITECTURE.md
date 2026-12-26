# System Architecture — Doctors Medical Clinics (Dr.M.C)

A lightweight, **zero-build-step static frontend** paired with **Firebase Cloud Firestore** for real-time content management and **multi-tab offline persistence**.

---

## High-Level Architecture

```mermaid
flowchart LR
    Visitor["Patient / Visitor Browser<br/>(Desktop & Mobile PWA)"]
    Admin["Clinic Staff Browser<br/>(/admin/ CMS)"]
    CDN["Static Host (Netlify / Vercel)<br/>HTML · CSS · JS · Images · SW"]
    Auth["Firebase Auth"]
    FS["Cloud Firestore<br/>(Real-time onSnapshot)"]
    Storage["Firebase Storage<br/>(Doctor Photos)"]
    WA["WhatsApp Deep Links<br/>(Bookings & Lab Inquiries)"]
    GMaps["Google Maps Embed"]

    Visitor --> CDN
    Visitor --> FS
    Visitor --> WA
    Visitor --> GMaps
    Admin --> CDN
    Admin --> Auth
    Admin --> FS
    Admin --> Storage
```

---

## Technology Stack

| Layer | Choice | Purpose |
| --- | --- | --- |
| **Markup & Layout** | HTML5, CSS3 (Grid, Flexbox, CSS Variables) | Zero-framework fast rendering, RTL/LTR mirroring, responsive mobile-first UI |
| **Client Logic** | Vanilla ES6+ JavaScript | Dynamic rendering, search, sliders, modals, WhatsApp dispatch, PWA lifecycle |
| **Localization** | Custom `i18n.js` engine | Instant AR (RTL) / EN (LTR) switching with `localStorage` persistence |
| **Iconography** | Font Awesome 6 + 10 inline SVG vectors | Crisp medical icons scaling cleanly in light/active states |
| **Typography** | Google Fonts (`Cairo`, `Plus Jakarta Sans`) | Optimized Arabic & English readability |
| **Authentication** | Firebase Auth (v9 Compat SDK) | Email/username login for Admin CMS staff |
| **Database** | Cloud Firestore (v9 Compat SDK) | Real-time cloud sync with `enablePersistence({ synchronizeTabs: true })` |
| **Media** | Client-side image compression + Firebase Storage | Fast, lightweight doctor portraits |
| **PWA** | `manifest.json` + `sw.js` | Standalone installation, static caching, offline fallback |
| **Hosting** | Netlify / Vercel | Pre-configured routing & security headers (`netlify.toml`, `_redirects`, `vercel.json`) |

---

## Repository Structure (Private Source Repo)

```text
DR-MC/
├── index.html                  # Public clinic website + SEO/JSON-LD + modals + PWA UI
├── manifest.json               # PWA Web App Manifest
├── sw.js                       # Service Worker (cache-first static, network live APIs)
├── netlify.toml                # Netlify build & HTTP security headers
├── _redirects                  # Netlify /admin/ routing & SPA fallback
├── vercel.json                 # Vercel trailing slash & /admin rewrite
├── robots.txt                  # Search engine crawler policy
├── sitemap.xml                 # Bilingual XML sitemap
├── admin/
│   ├── index.html              # Admin CMS shell, 9 tabs, modals
│   ├── admin.css               # Admin dashboard design system
│   └── admin.js                # Auth, RBAC guards, CRUD controllers, JSON backup/restore
└── assets/
    ├── css/
    │   └── style.css           # Public site stylesheet & custom SVG icon rules
    ├── js/
    │   ├── i18n.js             # AR/EN translation dictionary & switcher
    │   ├── doctors-data.js     # Seed data (21 specialties, 31 doctors, 8 services, 5 FAQs)
    │   ├── firebase-config.js  # Firebase initialization & multi-tab offline persistence
    │   ├── firebase-service.js # Firestore CRUD, smart merging, real-time listeners
    │   └── main.js             # UI engine, SVG icons, sliders, search, booking, PWA
    └── images/
        ├── logo.jpg            # Clinic brand mark & PWA icon
        └── doctors/            # 30+ specialist portrait assets
```

---

## Cloud Firestore Data Model

| Collection / Document | Contents | Sync Strategy |
| --- | --- | --- |
| `doctors/{docId}` | Bilingual doctor profile, category, qualifications, services, schedule, image, `active`, `order` | Real-time `onSnapshot` merged with local `DEFAULT_DOCTORS` |
| `specialties/{specId}` | Bilingual specialty name, description, icon identifier, `order` | Real-time `onSnapshot` merged with `SPECIALTY_ICON_OVERRIDE` & `DEFAULT_SPECIALTIES` |
| `services/{srvId}` | Bilingual clinic service title, Font Awesome icon, bullet points, `order`, `active` | Real-time listener merged with `DEFAULT_SERVICES` |
| `lab_packages/{pkgId}` | Bilingual package title, desc, icon, badge, tests list, `order`, `active`, `deleted` | Real-time listener merged with `DEFAULT_LAB_PACKAGES` |
| `faqs/{faqId}` | Bilingual question & answer, `order`, `deleted` | Real-time listener merged with `DEFAULT_FAQS` (auto-seeds if empty) |
| `settings/clinic_info` | Phones, international number, WhatsApp numbers, Google Maps URL, AR/EN address & hours, social links | Real-time `doc.onSnapshot` updating DOM elements & translation keys |
| `users/{uid}` | Staff profile (`uid`, `username`, `email`, `displayName`, `role`, `active`, `deleted`) | Checked on login & Auth state change for RBAC and revocation |

---

## Smart Merge & Resilience Strategy

1. **Zero-Latency First Paint:** Static seed data (`doctors-data.js` and `firebase-service.js`) loads immediately so visitors see content instantaneously even on slow networks.
2. **Smart Cloud Overlay:** When Firestore responds, cloud records override matching IDs while respecting soft-deletes (`deleted: true` / `active: false`), ensuring admin edits propagate immediately without losing default fallbacks.
3. **Offline Multi-Tab Persistence:** Firestore offline persistence (`synchronizeTabs: true`) + Service Worker static caching keep core browsing reliable during intermittent connectivity.
4. **Separate Routing for Clinic vs. Lab:** Clinic bookings and general inquiries route to the main clinic WhatsApp, while laboratory packages and lab consultations route directly to the dedicated laboratory WhatsApp line.

---

## Security & Role-Based Access Control (RBAC)

- **Username-to-Auth Mapping:** Staff sign in with a short username (`username` mapped to the clinic auth domain).
- **Immediate Revocation Check:** On every `onAuthStateChanged` event, the user's Firestore profile is checked; missing, `deleted: true`, or `active: false` profiles are immediately signed out with a clear rejection alert.
- **Role Separation:**
  - `super_admin` — Full access across all 9 tabs including **Users & Permissions**.
  - `editor` — Access to Doctors, Specialties, Services, Lab Packages, FAQs, Clinic Settings, and Backup tools. Hidden UI **plus** hard JavaScript guards:
    - Clears `#users` from `location.hash` and `localStorage` on login.
    - Blocks `switchTab('users')` and redirects back to `overview` with a permission toast.
    - Guards `loadUsersList()` so no user records are queried or rendered for non-super admins.
- **Safe User Creation:** New staff accounts are created using a temporary secondary Firebase app instance (`firebase.initializeApp(..., secondaryAppName)`), then deleted cleanly so the Super Admin never gets logged out of their active session.
- **HTTP Security Headers (`netlify.toml`):** `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`, `Referrer-Policy: strict-origin-when-cross-origin`, and strict `no-cache` headers on `sw.js`.

---

## Deployment & Caching

- **Netlify:** Deploy root (`.`) directly — `netlify.toml` sets security headers, PWA MIME/cache rules, and `_redirects` enforces trailing slash on `/admin/`.
- **Vercel:** Deploy root (`.`) directly — `vercel.json` enforces `trailingSlash: true` and rewrites `/admin` → `/admin/index.html`.
- **Cache Busting:** Versioned query strings (`?v=37.0`, `?v=38.0`) on CSS/JS assets guarantee visitors and staff immediately receive updates after each release.
- **Service Worker:** `sw.js` deliberately skips Firestore, Identity Toolkit, and Analytics URLs so dynamic cloud data is never served stale.
