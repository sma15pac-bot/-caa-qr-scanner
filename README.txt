CAA EXTERNAL QR SCANNER — HOSTING STEP

This package is the camera-scanner frontend only. It must be hosted as a top-level HTTPS webpage (GitHub Pages, Cloudflare Pages, or Netlify). It is not yet connected to the live CAA attendance page.

GITHUB PAGES QUICK SETUP
1. Sign in to GitHub and create a NEW repository named: caa-qr-scanner
2. Set repository visibility to Public (GitHub Pages requires a public repository on GitHub Free).
3. Upload index.html from this package to the repository root. Do not upload it inside another folder.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select branch main and folder /(root), then Save.
7. Wait for GitHub Pages to publish. The URL will look like:
   https://YOUR-GITHUB-USERNAME.github.io/caa-qr-scanner/
8. Open that URL on your phone or computer and send me the exact URL.

IMPORTANT
- Do not test the scanner by opening the hosted page directly. The starter intentionally requires it to be opened by the CAA attendance application so it can return the scanned token securely.
- Do not change or delete any existing attendance data or Apps Script deployment.
- The next step after hosting is to integrate the hosted URL into the existing Apps Script page, including a strict origin check and the existing server-side apiLookupStudent/apiConfirmAttendance calls.
- This page does not approve attendance or access the student database. Apps Script remains responsible for all validation and recording.
- Camera access requires HTTPS and browser permission. The scanner library is currently loaded from the pinned html5-qrcode 2.3.8 CDN URL; review/self-host the dependency before production use.
