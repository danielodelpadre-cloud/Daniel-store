# Secure Chat

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `secure-chat`).
2. Upload **all six files** from this folder to the repository root:
   `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site. Open the URL GitHub shows.

## Install on Android
1. Open the published HTTPS URL in Chrome.
2. Wait for the page to finish loading once while online.
3. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.
4. Confirm. The app will appear on the home screen with the Secure Chat icon.
5. Open it once while online so its app files are cached; then test offline mode.

## Important
- This is a browser-based Progressive Web App (PWA), not a Play Store APK.
- The app's encryption/decryption uses AES-256-GCM and requires a secure HTTPS origin.
- Both people must use the same shared password to decrypt a message. Do not send the password in the same message as the encrypted text.
- Messages are not delivered by a Secure Chat server. Use the app to encrypt/decrypt, then share the encrypted text through WhatsApp or SMS.
- Offline use is available after the app has been loaded and cached once online.
