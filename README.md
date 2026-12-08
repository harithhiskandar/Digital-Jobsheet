# GC Digital Jobsheet (prototype)

A digital version of the Globalcomm Work Order Form for highway CCTV breakdowns.
**One codebase** → web portal (supervisor / PIC in browser) + Android APK (technician).

## Flow

```
Ticket #100200 ──► Supervisor creates WO-K-100200 & assigns technician
                    │
                    ▼
Technician (APK) ─► 📍 Check-in on site (GPS + time)
                 ─► Before/after photos (auto-stamped: WO no, time, GPS, name)
                 ─► Service performed, equipment installed/returned, category, status
                 ─► Signs & "Submit for PIC sign-off"
                    │
                    ├─► WhatsApp / email link + 6-digit PIN to the PIC (remote sign-off)
                    └─► or "PIC signs on this device" if the PIC is beside the technician
                    ▼
PIC (any phone/PC, no install) ─► reviews report + photos ─► Verify & Sign  (or Request rework → back to technician)
                    ▼
Supervisor ─► Verified By signature ─► Closed ─► Jobsheet PDF (same layout as paper form + photo page)
                    (Postponed/Pending → one click "Create follow-up WO" = WO-K-100200-2)
```

No paper, no going back to the office for the form, nothing damaged by rain.

## Improvements over the paper form
- WO number generated from the ticket number (`#100200` → `WO-K-100200`), duplicates blocked
- GPS check-in & time-stamped proof photos (anti-dispute)
- Remote PIC sign-off by link + PIN, or on-the-spot signing on the technician's phone
- Rework loop with remarks; full activity log / audit trail
- Autosave + offline queue (works in tunnels / no-signal areas, syncs later)
- Dashboard with status counts, search by WO / ticket / camera ID / KM / technician
- Highway fields: highway, camera ID, KM marker, direction, priority
- Quick-text buttons for common fault descriptions
- Printable jobsheet that matches the paper template, with signatures and photo attachment

## Run the web portal + cloud server
```
npm start
```
Open http://localhost:8080. Data is saved in `server/data/db.json`.
Phones on the same Wi-Fi: open `http://<this-PC-IP>:8080`.

## Android APK
`android/app/build/outputs/apk/debug/app-debug.apk` → copy to phone and install (allow "install unknown apps").

- With no server set, the APK runs in **Demo mode** (data on the phone only).
- To go cloud: in the app open **Server settings** and enter the server URL (e.g. `http://192.168.1.20:8080`
  or your hosted `https://…`). Then technician, PIC and supervisor all see the same data live.

Rebuild after changing anything in `www/`:
```
npm run apk
```
(needs `JAVA_HOME` = `C:\Program Files\Android\Android Studio\jbr`)

## Demo users
- Supervisor: Ahmad Faizal / Nurul Huda
- Technicians: Ravi Kumar, Muhd Hafiz, Wong Kah Wai, Suresh Nair
- PIC: open the link from WhatsApp, or enter WO no. + PIN on the login page (PIN is shown on the WO after submit)

## Before production (not in this prototype)
- Real login (company accounts / Microsoft 365) and server-side permission checks; PIN check is only client-side now
- HTTPS hosting + database (PostgreSQL/Firebase/Supabase) + photo storage (S3/Azure Blob)
- Push/SMS notifications when a job is assigned or awaiting sign-off
- Server-generated PDF emailed to the PIC automatically on close
- Signed release APK (and iOS build if needed)
