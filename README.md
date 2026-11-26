# rclone-auth — sabil.cloud OAuth information site

Static informational website for the **cloud** Google OAuth app used by the owner with Rclone and personal Google Drive accounts.

## Deploy on GitHub Pages

1. Create PUBLIC repository `cybersabil/rclone-auth` (initialize with README or upload these files directly).
2. Upload `index.html`, `privacy.html`, `terms.html`, `style.css` and `.nojekyll` to the repository ROOT, **not** inside a folder.
3. Repository **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**.
4. Check that these URLs are really live:
   - https://cybersabil.github.io/rclone-auth/
   - https://cybersabil.github.io/rclone-auth/privacy.html
   - https://cybersabil.github.io/rclone-auth/terms.html
5. Only after the pages work, enter them in Google Auth Platform → Branding. Suggested Authorized Domain: `cybersabil.github.io` (subject to Google acceptance and domain verification requirements).

## Notes
- The app name in Google Cloud is `cloud`; this is mentioned visibly on the homepage.
- This repository is a **public** information site. NEVER commit `rclone.conf`, OAuth client secrets, access tokens, refresh tokens, or files from any Drive.
- Production publishing is controlled by Google; GitHub Pages hosting and verification acceptance are not guaranteed.
- Before publication, review the privacy and contact statements for accuracy and update as your actual data flows change.
