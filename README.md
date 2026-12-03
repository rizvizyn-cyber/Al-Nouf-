# Al Nouf Building Materials — Ledger & Inventory Repository

Web application and Firebase Firestore sync configuration for **Al Nouf Building Materials** (Al Sajaa Industrial Area, Sharjah, UAE).

## Repository Files
- `index.html`: Main single-file web application with Luxury Dark Glass & Brushed Gold UI, Stock-First inventory enforcement, anytime order status switching (`Pending` ↔ `Delivered` ↔ `Paid`), Customer vs. Supplier Khata logic, Cashbook, WhatsApp sharing, offline PDF generation, and live Firestore sync (`alnouf_ledgers/main_ledger`).
- `manifest.webmanifest`: PWA manifest for home screen installation (`standalone` mode).
- `sw.js`: Service worker for caching static app shell assets.
- `icon.svg`: Golden architectural emblem icon.
- `firestore.rules`: Firestore security rules for the `al-nouf-building-materia-b1a73` project.
- `firebase.json` & `.firebaserc`: Firebase Hosting & Firestore project configuration linked to `al-nouf-building-materia-b1a73`.

## Database & Hosting Notes
- Live Firestore document path: `alnouf_ledgers/main_ledger` (`companyName`, `payload`, `updatedAt`).
- Keep `allow read, write: if true;` in mind: it allows open read/write access to the database, so do not share your Firebase config or project details with untrusted parties.
- Host over `https://` (such as Firebase Hosting or GitHub Pages) for smooth PWA installation and reliable cloud sync.
