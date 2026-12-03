BBB 2026 FORM  –  installable app package
==========================================

FILES
  index.html            the form (your Supabase URL + key are already inside)
  manifest.webmanifest  app name, colours, icons (makes it installable)
  sw.js                 lets the app open fast and offline
  icons/                app icons
  supabase_setup.sql    run once in Supabase > SQL Editor (edit your email at the top)

A) JUST OPEN IN A BROWSER (no install)
  Double-click index.html. It works, but a file on your computer cannot be installed as an app.

B) INSTALL ON A PHONE  (needs the folder online, https)
  1. GitHub: create a repository > Add file > Upload files > drag ALL files and the icons folder
     (keep the same structure) > Commit.
  2. Repository > Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root) > Save.
  3. After ~1 minute the link is  https://YOUR-NAME.github.io/REPO-NAME/
  4. Open that link on the phone:
       Android (Chrome): tap the pink "Install app" button, or menu ⋮ > Install app.
       iPhone (Safari):  Share ⬆️ > Add to Home Screen.
  5. Send the same link to schools - they can open it in the browser or install it.

NOTES
  - Submitting always needs internet. Offline, the form opens but shows a red "offline" notice.
  - After you change index.html, change CACHE = 'bbb-form-v1' to 'bbb-form-v2' in sw.js so phones update.
  - Staff panel: tap the gear at the top right (sign in with your Supabase staff e-mail).
