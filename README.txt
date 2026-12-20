# Hahnemann Homoeo Dawakhana PWA — Version 1.0

## Included
- Mobile-first patient registration
- Patient ID generation (HD-00001...)
- Patient search by name, ID or mobile
- Case history, doctor's observations, prescription and follow-up date
- Print / Save as PDF
- JSON backup and restore
- Hindi/English interface toggle
- Offline app shell through service worker

## Deploy on GitHub Pages
1. Create a new GitHub repository (recommended private only if your plan supports Pages for private repos; otherwise understand that app files are public).
2. Upload the four files in this folder to the repository root.
3. In Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Open the HTTPS Pages URL in Chrome on Android.
5. Chrome menu (⋮) → Install app / Add to Home screen.

## Important patient privacy notes
- Patient records are stored in IndexedDB in the browser on the current device.
- This starter version does not encrypt records, provide staff accounts, cloud sync, or audit logs.
- Do not enter real patient data until a proper security review, encryption, device access controls, consent process, and backup/restore test are completed.
- Keep the phone protected with a strong screen lock. Do not use a shared/public device.
- Export backups are unencrypted JSON and must be stored securely.
- Browser storage can be cleared by the user, browser, or operating system. Export backups regularly.
- Use a private GitHub repository where possible, but note that GitHub Pages website content is publicly served in many configurations. Never put patient data in the repository.
