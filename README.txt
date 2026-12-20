Hahnemann Homoeo Dawakhana PWA — Version 2.0

BEFORE INSTALLING:
1. You already downloaded your Version 1 backup. Keep it unchanged and safe.
2. V2 uses a new separate local database. It will NOT automatically import V1 records or V1 backup.
3. This means your test record remains in the old V1 database, and the new V2 starts with an empty encrypted database. Keep the V1 site/backup until you have intentionally migrated any needed data.
4. Upload/replace index.html, manifest.webmanifest, sw.js and icon.svg in the GitHub repository, then commit.
5. Open the HTTPS site, refresh. If an old version appears, close the app and reopen it. Avoid clearing all site data.
6. On first launch, create a Doctor PIN of at least 8 characters. The PIN is not stored.
7. Use Backup to download encrypted JSON. Restore records using the PIN that was used to create the backup.

SECURITY:
- Uses Web Crypto AES-GCM encryption with PBKDF2 key derivation (310,000 iterations).
- Records are stored locally in the browser IndexedDB; nothing is sent to GitHub or a server.
- Forgotten PIN means records cannot be decrypted. Keep it safe.
- This is a starter app, not a certified clinical records system or completed security audit. PIN lock does not protect against compromised devices, malware, or someone with developer access to the browser.
- Backups are encrypted but still sensitive. Store them securely and test restore.
- No attachments, automatic reminders, staff accounts, or audit trail in this version.
- Do not enter real patient data until you have tested the app and reviewed applicable privacy/legal requirements.
