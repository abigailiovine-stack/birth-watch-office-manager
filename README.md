# Birth Watch Office Manager

A free, offline practice app for home-birth midwives and birth workers: phone intake, prenatals, labor and birth log, postpartum, labs, payments, calendar, tasks and a client map, all on one phone with no subscription and no server.

I built it because charting software for midwives is expensive, slow, and made for clinics. I wanted quick taps at a kitchen table or a birth, not paging through screens.

**Status:** in active testing (Build 15). I test every build in my own practice and send fixes back the same day.

The source code lives in a private repository and is available to reviewers on request.

## What it does
- **Phone intake:** new consult or current client, EDD, zip, parity, notes, and a to-do that becomes a calendar reminder.
- **Prenatal visits:** quick-tap cards (BP, pulse, edema, fundal height, FHT, complaints by body system with warnings first), editable buttons, past visits stay as recorded.
- **Labor & birth:** contraction timer, birth events, newborn timers, Summary of Birth.
- **Postpartum:** mother and baby checks, warning signs for both.
- **Labs and ultrasounds:** results with pregnancy reference ranges and flags.
- **Payments:** invoices, named discounts, receipts.
- **Calendar, appointments and tasks:** Home or Office visits, reminders that open the address in Google Maps or Waze.
- **Client map:** pins for clients and offices (OpenStreetMap / Leaflet).
- **Consents:** keeps signed consent PDFs with the chart.
- **Provider link with no server:** two midwives link once by QR code (ECDH key exchange), then share AES-GCM encrypted update files, or sync nearby offline (Nearby Connections). Newest record wins; nothing is deleted.
- **Offline guideline pop-ups** with links to published sources.
- Charts stay on the phone.

## Screenshots
All data shown is made up for testing (for example "Test Client One" and "Aria Testwell, 12 Maple Test Rd, Faketown").

| Home | Intake | Client hub |
|---|---|---|
| ![](screenshots/t1_home.png) | ![](screenshots/t2_intake.png) | ![](screenshots/t6_hub.png) |

| Prenatal | Birth log | Map |
|---|---|---|
| ![](screenshots/t7_pn.png) | ![](screenshots/t9_birthlog.png) | ![](screenshots/w15_map.png) |

More in [`screenshots/`](screenshots/).

## Tech
- Android app (Java `MainActivity` + WebView), minSdk 29
- App logic in plain HTML/CSS/JavaScript
- Leaflet + OpenStreetMap for maps, qrcode.js for linking, Web Crypto (ECDH + AES-GCM) for encrypted sharing
- Google Nearby Connections for offline phone-to-phone sync
- Local storage on the device; export/import files through the Android share sheet

## Source
The source is private. Reviewers who need to see it can request access. This public repo holds the README and screenshots only.

## How it was built
I wrote the requirements from my own birth work and tested every build hands-on, sending each bug with a screenshot. Grok Bot AI assistants wrote the code, ran automated end-to-end tests on an Android emulator before each build, and kept a build list from my notes. Fifteen builds so far.

## Privacy
No client data is in this repo. All examples are invented.
