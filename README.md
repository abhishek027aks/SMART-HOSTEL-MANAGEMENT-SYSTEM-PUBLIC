<div align="center">
  <img src="icon-192.png" alt="Smart Hostel Management logo" width="100" height="100">

  <h1>Smart Hostel Management System</h1>
  <p><strong>One account. One connected hostel. Every device.</strong></p>
  <p>Multi-hostel operations platform for admissions, accommodation, security, attendance, payments, resident services and parent access.</p>

  <a href="https://smart-hostel-website-wjip.onrender.com/"><img src="https://img.shields.io/badge/LIVE_WEBSITE-Open_SHMS-0875d1?style=for-the-badge" alt="Open the live SHMS website"></a>
  <a href="https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases/download/windows-v1.0.0/SHMS-Windows-Setup.exe"><img src="https://img.shields.io/badge/WINDOWS-Download_Setup.exe-0969da?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Setup.exe"></a>
  <a href="https://smart-hostel-website-wjip.onrender.com/#downloads"><img src="https://img.shields.io/badge/ANDROID-Install_PWA-16865d?style=for-the-badge&logo=android&logoColor=white" alt="Install the Android web app"></a>

  <p>
    <a href="https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases/tag/windows-v1.0.0">Windows release 1.0.0</a> ·
    <a href="https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases/download/windows-v1.0.0/SHA256.txt">Installer checksum</a> ·
    <a href="#features">Features</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-Vite-087ea4?logo=react&logoColor=white" alt="React and Vite">
    <img src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white" alt="Node.js and Express">
    <img src="https://img.shields.io/badge/MongoDB-Replica_Set-00684a?logo=mongodb&logoColor=white" alt="MongoDB replica set">
    <img src="https://img.shields.io/badge/Authentication-Google_%2B_JWT-4285f4?logo=google&logoColor=white" alt="Google and JWT authentication">
  </p>

  <img src="shms-product-tour.gif" alt="Animated SHMS product tour: operations dashboard, public website, fee management, and app downloads" width="960">
  <p><sub>Actual application screens, including an isolated demo database. Sample payment details are not payable.</sub></p>
</div>

---

## Download & install

| Platform | Get started | Requirements |
| :--- | :--- | :--- |
| **Web** | [Open website](https://smart-hostel-website-wjip.onrender.com/) | Supported browser, internet |
| **Windows 10 / 11** | [Download SHMS-Windows-Setup.exe](https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases/download/windows-v1.0.0/SHMS-Windows-Setup.exe) | Edge, Chrome or Brave, internet |
| **Android** | [Install Android app](https://smart-hostel-website-wjip.onrender.com/#downloads) | Chrome, internet |

### Windows — real installation wizard

1. Download **SHMS-Windows-Setup.exe** (approximately 2 MB).
2. Run the installer, select the optional desktop shortcut and click **Install**.
3. Launch **Smart Hostel Management** from the Start menu or Desktop.
4. Sign in using your authorized SHMS account.

The installer installs the online desktop launcher and includes a Windows uninstaller. No ZIP extraction, local database, or Node.js setup is needed for end users. It uses the supported browser's app mode for the hosted application, including the live Google sign-in experience. Windows may display an unknown-publisher warning because the installer is unsigned. Check the [official release](https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases/tag/windows-v1.0.0) and [SHA-256](https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases/download/windows-v1.0.0/SHA256.txt) before installation.

### Android — install from browser

Open the website in Chrome on your Android device, use **Install app** or Chrome's menu → **Add to Home screen**, and open SHMS from the new icon. Grant camera access where needed for QR scanning and photos. This is a browser-installed PWA, not a separate APK.

<p align="center"><img src="install-preview.jpg" alt="Public SHMS download section showing the Windows Setup and Android installation options" width="900"></p>

## Features

| Module | Operational capabilities |
| :--- | :--- |
| **Public portal & admissions** | Hostel directory, facilities, rules, photos, enquiries, Google-verified owner registration, reviewed student admissions |
| **Students & residence** | Student profile, private documents, family details, check-in, transfer requests, checkout and archive |
| **Hostels, rooms & beds** | Multiple hostel scopes, blocks and floors, occupancy, bed allocation and atomic room transfer |
| **Gate & attendance** | Student QR, authorized scans, entry/exit history, daily attendance and visitor permissions |
| **Outpass & leave** | Request, parent/warden review, digital approval, gate and return records |
| **Fee collection** | Owner-defined UPI/QR, bank/cash instructions, itemized fee invoices, submitted proofs, manual review and verified PDF/PNG receipts |
| **Mess & inventory** | Menus, meal attendance, meal cancellations, feedback, ingredients, expenses, stock and damaged/missing assets |
| **Complaints & maintenance** | Private complaint photos, assignment, repair progress, resolution review and resident feedback |
| **Communication & safety** | Notices, in-app notifications, visitor records, events, duty shifts, incidents and emergency help contacts |
| **Reports & records** | Dashboard analytics, date-filtered reports, CSV/XLSX exports, browser print/PDF and audit trails |
| **Security & recovery** | Tenant-scoped roles, hashed passwords, Google verification, session revocation and operator-controlled encrypted backup/recovery |

<p align="center"><img src="dashboard-preview.jpg" alt="Owner dashboard with synthetic students, rooms and bed occupancy" width="900"><br><sub>Owner dashboard — isolated demonstration records, not production hostel data.</sub></p>

### Payment and receipt workflow

```mermaid
flowchart LR
    A[Owner creates itemized fee] --> B[Student or linked parent views fee]
    B --> C[Pay directly to hostel]
    C --> D[Submit payment proof]
    D --> E{Authorized review}
    E -->|Verified| F[Immutable receipt]
    E -->|Rejected| G[Request corrected proof]
    F --> H[PDF and PNG download]
    F --> I[Public QR verification]
```

Receipts contain recorded hostel, student, billing, payment and authorized-signatory information. The same verified receipt is available to the permitted Admin/Accountant, student and linked parent. The QR exposes limited verification information only. SHMS does not hold funds or automatically confirm bank settlement; authorized hostel staff verify payment.

## User roles

| Role | Assigned access |
| :--- | :--- |
| **Owner / Admin** | Registered hostel setup, accounts, roles, admissions, facilities, finance and settings |
| **Warden** | Operations, attendance, permissions, room allocation, outpasses and complaint review |
| **Guard** | QR gate verification, entries/exits and approved visitor workflows |
| **Student** | Personal record, hostel facilities, requests, fee payments, receipt downloads and notices |
| **Parent** | Records and services for specifically linked students |
| **Accountant** | Authorized fee invoices, payment review, records and fee clearance |
| **Maintenance Staff** | Assigned maintenance and repair tasks |
| **Mess Manager** | Menu, meal records, stock and mess expenses |

A platform-level system administrator has separate privileged controls. Public registration does not allow a user to assign themselves arbitrary roles inside another hostel. Owner Google verification confirms the account email; a camera photo alone is not proof of legal identity or hostel ownership.

## System architecture

```mermaid
flowchart TD
    WEB[Public website / browser]
    WIN[Windows installed launcher]
    PHONE[Android installed PWA]
    WEB --> APP[React + Vite application]
    WIN --> APP
    PHONE --> APP
    APP --> AUTH[Express API: JWT and Google verification]
    AUTH --> RBAC[Role and tenant authorization]
    RBAC --> LOGIC[Hostel operations and transactions]
    LOGIC --> DB[(Central MongoDB replica set)]
    LOGIC --> AUDIT[Audit and notification records]
```

The website, installed Windows launcher and Android PWA use the same online application and centralized database. There are no separate device copies of hostel data. Some existing screens reload on refresh rather than instantly receiving push updates. Internet access is required, and offline writes are not queued.

### Technology stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React, Vite, JavaScript, CSS, responsive PWA |
| API | Node.js, Express, Mongoose |
| Database | MongoDB replica set with transactional workflows |
| Authentication | Google Identity Services, verified Google tokens, JWT, role and tenant checks |
| Desktop installer | C# launcher, Inno Setup, Windows build/test workflow |
| Hosting | Render web frontend and application API |
| File outputs | PNG, PDF receipts, CSV, XLSX, browser report print/PDF |

## Source code & usage

This is the official product showcase and installation repository. SHMS application source code and deployment configuration are maintained privately. The public repository contains only the product information and demonstration media; release downloads contain the Windows installer and checksum. All rights in the application source code are reserved to their respective owners.

## Release verification & limitations

- The previous full isolated backend run passed **156 tests**, and the production frontend build passed.
- Owner, Student and Parent receipt downloads were tested with matching PDF/PNG files; public receipt verification was checked without exposing private student information.
- Windows Setup **1.0.0** was compiled on a Windows runner; installation, executable startup smoke test and uninstallation succeeded. The downloaded installer matched its published SHA-256.
- The download section was tested at 1920, 1440, 390 and 320 pixels. Real-account Google sign-in, physical-device camera use and end-user acceptance remain separate checks.
- The app is online-first. Automatic bank/payment-provider settlement, paid SMS/WhatsApp delivery, native Android APK, partial fee payments and fully offline synchronization are not included. The Windows launcher is unsigned. Hosting quotas and cold starts remain subject to the hosting provider.

---

<div align="center">
  <strong>Smart Hostel Management System</strong><br>
  Maintained by <a href="https://github.com/abhishek027aks">@abhishek027aks</a><br>
  <a href="https://smart-hostel-website-wjip.onrender.com/">Open website</a> ·
  <a href="https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/releases">Downloads and release history</a> ·
  <a href="https://github.com/abhishek027aks/SMART-HOSTEL-MANAGEMENT-SYSTEM-PUBLIC/issues">Report an issue</a>
</div>
