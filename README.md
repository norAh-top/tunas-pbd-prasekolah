# Tunas PBD Prasekolah

Static demonstration site for the Tunas preschool assessment dashboard and the embedded Misi Ceria learning game.

## Publish with GitHub Pages

The ZIP package contains the site files at its root. Extract the ZIP, upload its files to the root of a new GitHub repository, then open **Settings → Pages** and choose **Deploy from a branch → `main` → `/(root)`**. Save and share the published URL shown there.

If you publish this repository without extracting the ZIP, choose **`main` → `/docs`** instead. The entry page is `index.html`; `misi-ceria-embed.html` must remain beside it because the dashboard loads it in an iframe. `starfall.html` is a separate copy of the original rail shooter.

## Data and privacy

This is a static prototype. Teacher and game records are stored in the browser's local storage on each device. They are not uploaded to GitHub or shared between teachers or devices. Do not enter real pupil personal information in this demo. A shared, multi-teacher system needs a secure backend, accounts, backups, and access controls.

Game scores are learning-practice evidence and do not automatically determine a KPM Tahap Penguasaan (TP). Teachers should use the current curriculum's Standard Prestasi and professional judgement.
