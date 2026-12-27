# Uttarakhand Mahotsav 2027 – GitHub Pages + Firebase

## Included
- `index.html`: responsive public dashboard and member registration form.
- `assets/`: original banner and three sponsor logo images extracted from the uploaded snapshot.
- `seed-data.json`: 90 societies, 3 sponsors, 11 organisers, empty posters and meetings arrays.
- `firestore.rules`: public read rules for public information, public member-create-only, admin-only member read/edit/delete.

## Important source limitation
The uploaded source was `uttarakhand-mahotsav-snapshot.html`, not the original live Claude artifact. The contact-picture image and the original Program information content were not present in that snapshot, so a labelled placeholder and basic program panel are used.

## Deploy to GitHub Pages
1. In your repository `Devendra-rawat979/uttarakhand-mahotsav`, choose **Add file → Upload files**.
2. Upload `index.html`, `firestore.rules`, `seed-data.json`, and the entire `assets` folder. Commit to `main`.
3. Open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. Wait for GitHub Pages to publish. Expected URL: `https://devendra-rawat979.github.io/uttarakhand-mahotsav/`. It is not live until GitHub confirms deployment.

## Firebase setup
1. In Firebase Console open Firestore Database and create the database if it does not exist.
2. Create collection `stats`, document ID `public`, fields: `memberCount` (number) = `0`, `lastRegistrationId` (string) = `setup`.
3. Publish the contents of `firestore.rules` in Firestore → Rules.
4. Create an admin user in Firebase Authentication (Email/Password provider). Copy that user's UID and replace `REPLACE_WITH_ADMIN_UID` in the rules with the real UID, then publish rules again. Add more admin UIDs as quoted strings separated by commas. No admin UI or login prompt is exposed on the public page.
5. Seed public collections `societies`, `sponsors`, `organisers` from `seed-data.json` if you want the data to be served from Firestore. The site already shows the bundled snapshot values until Firestore collections contain documents. Document fields: `name`, `role` (for sponsors/organisers), and `order` (number). For societies use `name` and `order`.
6. `posters` and `meetings` can be populated by admins in Firestore; the Program information tab listens for their updates.

## Privacy and security
- Member names, mobile numbers, villages, professions and email addresses are not publicly readable in Firestore. Only the aggregate count is public. Admins can read/edit/delete member records.
- Anyone can submit a member registration. Firestore rules validate required fields, but public forms can still receive spam; enable Firebase App Check / add moderation before using this for sensitive or high-volume registrations.
- The Firebase web config in `index.html` is a public client configuration, not a service-account secret. Never publish service-account JSON or private keys.
- Admin UID allowlisting must be completed before admins can read or manage member records.
