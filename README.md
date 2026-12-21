# NOO.exe

A one-minute, mobile-first interactive digital horror experience by NOO LABS.

## Run locally
Open `index.html` in a modern browser. It is a standalone page: no build step, packages, downloads, external scripts, fonts, or runtime services are required.

## Publish
The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the site to GitHub Pages whenever changes are pushed to `main`, and can also be started manually from the Actions tab.

After the first successful deployment, the site URL is:

https://lamzesh.github.io/NOO-exe/

## Safety and privacy
- Visual simulation only. It does not execute system commands or install software.
- No access to files, camera, microphone, contacts, location, notifications, or other device data.
- No data collection, cookies, analytics, or local storage.
- The sound is generated locally by the browser after the visitor starts the experience.
- Sound can be muted; the visitor can stop at any moment with the on-screen control or Escape.
- The final screen clearly reveals the prank.

## Editing
All HTML, CSS, and JavaScript are contained in `index.html`. Edit that file and push the change to `main`; the Pages workflow will redeploy the site.
