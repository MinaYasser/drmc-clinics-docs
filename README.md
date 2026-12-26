<div align="center">

<img src="./screenshots/01-hero-desktop.png" alt="Doctors Medical Clinics (Dr.M.C) — El Obour City" width="820" />

# Doctors Medical Clinics (Dr.M.C) — Official Public Documentation

**عيادات دكتور كلينيك التخصصية • Integrated Medical Complex in El Obour City, Egypt**

[![Live Site](https://img.shields.io/badge/Website-drmc--clinics.com-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white)](https://drmc-clinics.com/)
[![HTML5](https://img.shields.io/badge/HTML5-CSS3_&_ES6+-E34F26?style=for-the-badge&logo=html5&logoColor=white)](./ARCHITECTURE.md)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=000)](./ARCHITECTURE.md#firebase-cloud-sync--data-layer)
[![PWA](https://img.shields.io/badge/PWA-Installable-0B132B?style=for-the-badge&logo=pwa&logoColor=white)](./FEATURES.md#8-progressive-web-app-pwa--mobile-ux)
[![Bilingual](https://img.shields.io/badge/i18n-AR_(RTL)_%2F_EN_(LTR)-10B981?style=for-the-badge)](./FEATURES.md#1-bilingual-experience-arabic-rtl--english-ltr)
[![SEO](https://img.shields.io/badge/SEO-JSON--LD_Medical_Schema-0284C7?style=for-the-badge)](./FEATURES.md#9-seo-local-geo-targeting--structured-data)

**📖 Read in Arabic:** [النسخة العربية الكاملة (README_AR.md)](./README_AR.md) · **✨ Detailed Features:** [FEATURES.md](./FEATURES.md) · **🏗️ Architecture:** [ARCHITECTURE.md](./ARCHITECTURE.md)

> **Note:** This repository contains **public documentation, feature breakdowns, architecture notes, and UI screenshots only**. Production source code is maintained privately in [`MinaYasser/drmc-clinics`](https://github.com/MinaYasser/drmc-clinics).

</div>

---

## What Is Dr.M.C Clinics?

**Doctors Medical Clinics (عيادات دكتور كلينيك التخصصية — Dr.M.C)** is a modern, installable **bilingual (Arabic RTL / English LTR) medical clinic web platform and cloud-synced Admin CMS** built for one of El Obour City's leading multi-specialty medical centers.

Patients can browse **21 medical specialties** and **31+ specialist doctors & consultants**, search instantly by name/specialty/schedule, inspect detailed doctor profiles, book appointments directly through **WhatsApp** in one tap, explore **8 clinic services** and **9 diagnostic lab packages**, navigate via interactive **Google Maps**, and install the platform as a **Progressive Web App (PWA)**.

Behind the scenes, clinic staff manage every single piece of live content—doctors, specialties, lab packages, services, FAQs, clinic settings, and user roles—through a **real-time Firebase-powered Admin Dashboard (`/admin/`)** with **Role-Based Access Control (Super Admin vs. Content Editor)**.

---

## Platform Snapshot

- **21+** Medical Specialties *(with **10 bespoke custom vector SVG medical icons**)*
- **31+** Consultants, Professors & Senior Specialists
- **8** Integrated Clinic Services & Amenities
- **9** Diagnostic Laboratory Packages
- **5** Bilingual Patient FAQs *(expandable live via Admin CMS)*
- **100%** Real-time Cloud Sync via **Firebase Firestore** + multi-tab offline persistence

---

## Key Highlights & Features

| Feature | Description |
| --- | --- |
| 🌐 **Full Bilingual AR / EN Engine** | Structured localization engine (`i18n.js`) supporting Arabic (`RTL`) and English (`LTR`) with mirrored layout, dual Google Fonts (`Cairo` + `Plus Jakarta Sans`), and `dir="ltr"` phone formatting safety. |
| 🎨 **10 Bespoke Custom Medical SVG Icons** | Handcrafted inline vector icons for **General & Pediatric Surgery** (Surgeon & Scalpel), **Nephrology** (Kidneys), **Urology** (Bladder), **Gastroenterology** (Liver), **Orthopedics** (Knee Joint), **Pediatric Orthopedics** (Child Arm Sling & Cast), **OB/GYN** (Pregnant Woman Profile), **ENT** (Ear & Canal), **Rheumatology** (DNA Helix), and **Dermatology** (Skin & Hair Follicle). |
| 🔍 **Instant Real-Time Search Engine** | Dual synchronized search bars (Hero & Doctors section) filtering instantly across doctor names, titles, specialties, and schedules in Arabic and English. |
| 🩺 **Interactive Specialty Sliders & Doctor Cards** | Horizontal pill filter bar with live doctor counts, scroll arrows & pagination dots; responsive doctor slider tracks grouped by specialty (`3 cards` desktop / `1 card` mobile). |
| 👤 **Doctor Profile Popup Modal** | Full doctor biography, academic qualifications, offered treatments & services, clinic schedule, and one-click pre-filled WhatsApp booking button. |
| 📅 **Smart WhatsApp Appointment Booking** | Structured booking form with `+2` Egyptian phone prefix, dynamic specialty-to-doctor dropdown filtering, date/time picker, visit type selection, and instant formatted WhatsApp message dispatch. |
| 🏥 **8 Clinic Services & Equipment Cards** | Cloud-synced showcase covering sterilization protocols, waiting lounges, licensed lab, 4D ultrasound/Echo/EMG, therapy sessions, 24/7 emergency & home nursing, online consultations (Egypt & international), and customer support. |
| 🧪 **9 Diagnostic Lab Packages** | Full CRUD-managed medical checkup packages (Comprehensive, Diabetes, Thyroid, Anemia, Fertility, Pregnancy, Weight Control, Hair Loss, Bone Health) with dedicated lab WhatsApp inquiry routing. |
| 🗺️ **Interactive Location & Google Maps** | Embedded Google Maps widget, detailed address, local + international contact lines, working hours, direct directions link, and WhatsApp location request button. |
| ❓ **Dynamic Patient FAQ Accordion** | Cloud-synced Arabic/English FAQ accordion with smooth single-open toggle and automatic default seeding. |
| 📲 **Installable PWA & Mobile Sticky Dock** | Web App Manifest, Service Worker caching (`sw.js`), smart install banner (`beforeinstallprompt`), step-by-step **iOS Safari** install modal, floating Call/WhatsApp FABs, and sticky mobile action bar. |
| 🛡️ **Real-Time Admin CMS (`/admin/`) & RBAC** | 9-tab Firebase Auth + Firestore CMS covering Doctors, Specialties, Services, Lab Packages, FAQs, Clinic Settings, JSON Backup/Restore, and **Super Admin-only Users & Permissions** with strict route & data guards. |
| 🚀 **SEO & Local GEO-Targeting** | Comprehensive **JSON-LD Schema.org** (`MedicalClinic`, `Physician`, `FAQPage`, `BreadcrumbList`), `hreflang`, Open Graph, Twitter Card, `geo.*` tags for El Obour City, `sitemap.xml`, and `robots.txt`. |

---

## Screenshots Showcase

### Public Portal — Desktop (1440×900)

| Hero Section (Arabic RTL) | Specialties & Doctors Directory |
| :---: | :---: |
| ![Hero Desktop](./screenshots/01-hero-desktop.png) | ![Specialties and Doctors](./screenshots/02-specialties-doctors.png) |

| Doctor Profile Popup Modal | Specialty Filter (Custom SVG Medical Icons) |
| :---: | :---: |
| ![Doctor Profile Modal](./screenshots/03-doctor-modal.png) | ![Surgery Filter](./screenshots/04-specialty-filter-surgery.png) |

| Clinic Services & Amenities (8 Modules) | Smart WhatsApp Booking Form |
| :---: | :---: |
| ![Clinic Services](./screenshots/05-services-section.png) | ![Appointment Booking](./screenshots/06-booking-section.png) |

| Diagnostic Lab Packages (9 Packages) | Location & Interactive Google Map |
| :---: | :---: |
| ![Lab Packages](./screenshots/07-lab-packages.png) | ![Location and Map](./screenshots/08-location-map.png) |

| Dynamic FAQ Accordion | Comprehensive Footer |
| :---: | :---: |
| ![FAQ Section](./screenshots/09-faq-section.png) | ![Footer](./screenshots/10-footer.png) |

### Localization, PWA & Admin CMS

| English (LTR) Hero Layout | Installable PWA Floating Banner |
| :---: | :---: |
| ![English Hero LTR](./screenshots/11-hero-english-ltr.png) | ![PWA Install Banner](./screenshots/12-pwa-install-banner.png) |

| Admin CMS Login Portal (`/admin/`) |
| :---: |
| ![Admin CMS Login](./screenshots/13-admin-login.png) |

### Mobile App Experience (390×844)

| Mobile Hero + Sticky Call/WhatsApp Bar | Mobile Specialty Pills & Doctor Slider |
| :---: | :---: |
| <img src="./screenshots/14-mobile-hero.png" width="300" alt="Mobile Hero" /> | <img src="./screenshots/15-mobile-doctors.png" width="300" alt="Mobile Doctors" /> |

---

## Tech Stack Snapshot

- **Frontend:** Vanilla HTML5 · Modern CSS3 (Custom Properties, Grid, Flexbox, RTL/LTR) · ES6+ JavaScript (zero build step)
- **Cloud Backend:** Firebase v9 Compat (**Authentication**, **Cloud Firestore** with real-time `onSnapshot` listeners & multi-tab offline persistence, **Firebase Storage**)
- **Icons & Typography:** Font Awesome 6 · 10 Custom Inline SVG Medical Icons · Google Fonts (`Cairo` & `Plus Jakarta Sans`)
- **PWA & Offline:** Web App Manifest (`manifest.json`) · Service Worker (`sw.js`) · `beforeinstallprompt` + iOS Safari install guide
- **Hosting Ready:** Netlify (`netlify.toml` + `_redirects`) · Vercel (`vercel.json`)

Full technical breakdown → [ARCHITECTURE.md](./ARCHITECTURE.md)

---

## Documentation Index

- [README_AR.md](./README_AR.md) — الشرح الكامل باللغة العربية
- [FEATURES.md](./FEATURES.md) — Module-by-module feature catalog (Public Portal + Admin CMS)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — Architecture, data flow, Firestore collections, RBAC security & deployment

---

## Official Clinic Information

- **Website:** [https://drmc-clinics.com](https://drmc-clinics.com/)
- **Local Hotline & WhatsApp:** `+20 101 699 3308` · `+20 115 402 2240`
- **International / Outside Egypt:** `+20 112 769 9631`
- **Lab Consultations WhatsApp:** `+20 111 714 4620`
- **Location:** El Obour City, 1st District, Global Center Towers, in front of Islamic Complex, behind Vodafone, next to Obour Center
- **Working Hours:** Saturday – Thursday, 10:00 AM – 11:00 PM *(Friday: Emergencies, surgeries & prior bookings on `+201127699631`)*

---

<div align="center">

Designed & developed by **[Minova Enterprise](https://minovaenterprise.com/)** • **Doctors Medical Clinics (Dr.M.C)**

</div>
