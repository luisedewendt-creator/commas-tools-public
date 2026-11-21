# Commas Sales Tools

Public static site for shareable AE sales tools.

- `bnpl-application-console.html` is open.
- `ae-second-brain.html`, `bnpl-impact-calculator.html`, and `commas-ae-call-monitor.html` are encrypted with staticrypt. They prompt for a password.
- Archived second-brain v1 and v2 are not published.

The password is not stored in this repository.

## Update the site

1. Edit the source HTML privately (do not commit unencrypted internal tools here).
2. Re-encrypt the protected pages with staticrypt, using the existing sales-tools password, and replace the encrypted files in this repo.
3. Keep the application console as plain HTML if it should stay public.
4. Commit and push to `main`. GitHub Pages deploys automatically.

## Local

Open `index.html` in a browser.
