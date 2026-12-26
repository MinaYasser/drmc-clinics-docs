# Complete Feature Catalog — Doctors Medical Clinics (Dr.M.C)

A module-by-module breakdown of every feature built into the **Dr.M.C Clinics** public portal and Admin CMS.

---

## Public Website Modules

### 1. Bilingual Experience (Arabic RTL & English LTR)
- Full localization dictionary in `assets/js/i18n.js` covering navigation, hero, stats, sections, booking form, modals, footer, and PWA prompts.
- Dynamic `dir="rtl"` / `dir="ltr"` and `lang="ar"` / `lang="en"` switching persisted in `localStorage`.
- Paired typography: **Cairo** for Arabic and **Plus Jakarta Sans** for English.
- Safe `dir="ltr"` formatting on phone numbers and international dial links so numbers never invert in RTL layouts.
- Bilingual data fields (`name`/`nameEn`, `title`/`titleEn`, `qualifications`/`qualificationsEn`, `services`/`servicesEn`, `schedule`/`scheduleEn`, `questionAr`/`questionEn`, `answerAr`/`answerEn`) across all entities.

### 2. Custom Medical Iconography (10 Handcrafted Vector SVGs)
- **10 custom inline SVG icons** defined in `assets/js/main.js` and mirrored in `admin/admin.js`:
  - **Solid-filled bold icons** (`fill: currentColor`): Kidneys (`nephrology`), Urinary Bladder (`urology`), Liver (`gastroenterology`), Knee Joint & Bone (`orthopedics`), Skin & Hair Follicle (`dermatology`).
  - **Crisp outline icons** (`fill: none; stroke: currentColor`): Surgeon & Scalpel (`surgery`, `pediatric-surgery`), DNA Double Helix (`rheumatology`), Child with Arm Sling & Cast (`pediatric-orthopedics`), Pregnant Woman Profile (`gynecology`), Ear & Canal (`ent`).
- Automatically invert color cleanly between idle (dark slate `#1e293b`), hover, and active selected states (white).
- Backed by **Font Awesome 6** icons for remaining medical specialties (`pediatrics`, `internal`, `oncology`, `cardiology`, `pediatric-cardiology`, `neurology`, `psychiatry`, `speech-therapy`, `nutrition`, `lab`).

### 3. Specialty Directory & Doctors Slider Engine
- **21 Medical Specialties:** Pediatrics, General Surgery, Internal Medicine & Diabetes, Gastroenterology & Hepatology, Oncology, Cardiology, Pediatric Cardiology, Pediatric Surgery, Dermatology & Laser, Rheumatology & Immunology, Neurology, ENT, OB/GYN, Orthopedics & Spine, Pediatric Orthopedics, Urology & Andrology, Psychiatry & Family Counseling, Speech Therapy, Clinical Nutrition, Clinical Pathology & Medical Lab, and Nephrology.
- Scrollable specialty pill filter bar with live doctor counts, previous/next scroll arrows, and pagination indicator dots.
- Grouped doctors sections with responsive horizontal sliders (`3 cards` per row on desktop, `1 card` per slide on mobile) and overlay arrow navigation.
- Singular/plural Arabic labels (e.g., `1 طبيب استشاري` / `3 أطباء استشاريين`).
- Clickable **Active Category Banner** with quick reset to *All Specialties*.

### 4. Instant Search & Doctor Profile Modal
- Synchronized live search across both the **Hero search bar** and the **Doctors section search bar**.
- Matches doctor names, academic titles, specialty names, and schedules in both Arabic and English.
- **Single-instance Doctor Profile Modal** displaying:
  - Doctor portrait, full name, specialty title
  - Biography
  - Academic qualifications list
  - Clinical services & treatments list
  - Clinic schedule highlight box
  - One-click pre-filled WhatsApp booking button for that exact doctor

### 5. Clinic Services & Amenities (8 Dynamic Modules)
1. Highest Sterilization & Infection Control Standards
2. Comfortable Air-Conditioned Waiting Lounges
3. Integrated Diagnostic Laboratory *(Ministry of Health licensed + home sampling + WhatsApp results)*
4. State-of-the-Art Ultrasound & Diagnostics *(4D Ultrasound, Echo, ECG, EMG, NCS, Endoscopy)*
5. Specialized Therapy & Clinical Sessions *(Speech therapy, CBT, family counseling, dermatology care)*
6. Emergency Care & 24/7 Home Nursing *(Suturing, casting, IV fluids, injections, nebulizer & oxygen)*
7. Online Consultations *(Inside & outside Egypt via video call)*
8. Dedicated Customer Support & Follow-up

### 6. Smart Appointment Booking Form (WhatsApp Integration)
- Patient/guardian name input
- Phone input with fixed `+2` Egyptian country code prefix
- Dynamic **Specialty → Doctor** cascading dropdown (automatically filters available doctors in the selected specialty)
- Native date & time picker (`datetime-local`)
- Visit type selector (First-time visit, Consultation / Re-visit, Lab/Imaging follow-up, Home visit / Nursing, Online consultation)
- Generates a cleanly formatted bilingual WhatsApp reservation message and opens WhatsApp directly
- Accompanied by direct local hotline and international call box

### 7. Diagnostic Laboratory Packages (9 Dynamic Packages)
1. Comprehensive Full Body Health Checkup Package *(Most Popular badge)*
2. Diabetes Care & Monitoring Package
3. Thyroid Function & Metabolism Package
4. Anemia & Iron Deficiency Profile
5. Fertility & Reproductive Hormones Package
6. Antenatal & Pregnancy Care Package
7. Obesity, Weight Control & Metabolism Package
8. Hair Loss & Scalp Health Package
9. Bone Health & Joint Screening Package
- Dedicated **lab WhatsApp routing** (`+20 111 714 4620`) separates laboratory inquiries from general clinic booking (`+20 101 699 3308`).
- Full-scope banner highlighting hematology, biochemistry, hormones, immunology, and microbiology cultures.

### 8. Progressive Web App (PWA) & Mobile UX
- Web App Manifest (`manifest.json`) with standalone display, `#0d9488` theme color, `#0b132b` background, RTL direction, and medical category metadata.
- Service Worker (`sw.js`) caching core static assets for fast loading and offline fallback while bypassing live Firestore/Auth/Analytics endpoints.
- Floating install banner (`beforeinstallprompt`) for Android/Chrome/Edge with session dismissal.
- Step-by-step **iOS Safari** visual install guide modal (`Share → Add to Home Screen → Add`).
- Desktop floating Call & WhatsApp buttons + sticky mobile bottom action bar.
- Responsive mobile slide-out navigation drawer with backdrop.

### 9. SEO, Local GEO-Targeting & Structured Data
- Comprehensive **JSON-LD Schema.org `@graph`**: `MedicalClinic` / `MedicalBusiness` / `LocalBusiness`, `Physician` entries, `FAQPage`, and `BreadcrumbList`.
- Local GEO meta tags (`EG-KB`, El Obour City coordinates, `ICBM`).
- Open Graph (`og:*`) and Twitter Card tags for rich link previews.
- Bilingual `hreflang` alternates (`ar`, `en`, `x-default`).
- Pre-configured `sitemap.xml` and `robots.txt`.
- DNS prefetch & preconnect hints for fonts, icons, and maps.

### 10. Dynamic Patient FAQ & Interactive Location
- **Location Section:** Detailed address, local + international numbers, working hours, embedded interactive Google Maps iframe, direct Google Maps directions button, and WhatsApp location-pin request button.
- **FAQ Accordion:** 5 default bilingual questions synced live with Cloud Firestore with smooth single-item expand/collapse animation.

---

## Admin CMS Dashboard Modules (`/admin/`)

Protected by **Firebase Authentication** and **Cloud Firestore role lookup**:

| Tab | Access | Capabilities |
| --- | --- | --- |
| **Overview (`نظرة عامة`)** | Super Admin & Editor | Live counts (doctors, specialties, users, booking numbers) and quick-action buttons. |
| **Doctors (`إدارة الأطباء`)** | Super Admin & Editor | Full CRUD, search & category filter, client-side image compression/upload, bilingual tag managers for qualifications & services, schedule, badge, bio. |
| **Specialties (`إدارة التخصصات`)** | Super Admin & Editor | Full CRUD, live doctor count per specialty, Font Awesome or custom SVG medical icon rendering. |
| **Users & Permissions (`المستخدمين والصلاحيات`)** | **Super Admin Only** | Create moderator/admin accounts (via secondary Firebase app so current session stays active), edit name/role/password, deactivate/delete users. Strict route & data guard blocks editors even on direct `#users` URLs. |
| **Clinic Services (`خدمات وتجهيزات العيادة`)** | Super Admin & Editor | Full CRUD, live Font Awesome icon preview, bilingual bullet points, display ordering. |
| **Lab Packages (`باقات التحاليل`)** | Super Admin & Editor | Full CRUD, live icon preview, badge tag, bilingual descriptions & test lists, display ordering. |
| **FAQs (`الأسئلة الشائعة`)** | Super Admin & Editor | Full CRUD with bilingual questions and answers + real-time website sync. |
| **Clinic Settings (`إعدادات العيادة`)** | Super Admin & Editor | Live update of phones, international number, WhatsApp booking number, Google Maps link, AR/EN address, AR/EN working hours, Facebook & Instagram URLs. |
| **Backup & Safety (`النسخ الاحتياطي والأمان`)** | Super Admin & Editor | One-click full **JSON backup export** and **JSON restore** with confirmation modal and progress toasts. |

### Additional Admin UX Features
- Responsive collapsible sidebar with mobile backdrop.
- Real-time cloud connection status indicator pill (`متصل بالسحابة`).
- Custom styled confirmation modal (`showAdminConfirm`) and toast notifications (`showToast`).
- Deleted/deactivated user lockout immediately signs out revoked accounts upon auth state check.
- Automatic local-data fallback when offline or unconfigured.
