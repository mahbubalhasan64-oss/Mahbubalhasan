# Mahbub Al Hasan — Personal Portfolio

A clean, responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript. The visual system uses white, black, green and red, with subtle floating motion and reduced-motion accessibility support. No package installation or build step is required. Photographs are stored locally in `assets/`.

## Project files

- `index.html` — page content and structure
- `style.css` — responsive styling, colour system and animations
- `script.js` — mobile navigation and current-year footer
- `assets/` — portfolio photographs and the supplied nominee-profile screenshot
- `favicon.svg` — browser tab icon
- `vercel.json` — Vercel configuration

## Preview locally

Open `index.html` in a browser, or run this from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Upload to GitHub

1. Extract the ZIP file.
2. Create a new GitHub repository, for example `mahbub-al-hasan-portfolio`.
3. Upload the contents of this folder to the repository root (not the ZIP itself).
4. Make sure `index.html`, `style.css`, `script.js`, `vercel.json`, `favicon.svg`, `.gitignore`, this README and the complete `assets` folder are at the top level.
5. Commit the files to the `main` branch.

## Deploy with Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import the GitHub repository.
3. Set **Root Directory** to `./`.
4. Choose **Other** as the Framework Preset.
5. Leave the Build Command empty; this is a static HTML website and does not need a build step.
6. Deploy. Vercel will provide a public `*.vercel.app` address.

## Update the website

Edit the HTML, CSS or JavaScript files, or replace photographs in `assets/` while keeping their filenames (or update the matching paths in `index.html`). Commit and push changes to GitHub; Vercel can automatically deploy updates from the connected production branch.

## Before publishing

- Verify the spelling and wording of all roles, awards, nominations and dates.
- Confirm that photographs and the nominee-profile screenshot are appropriate to publish publicly, including permission from people shown where needed.
- Review contact details and any personal information before making the repository public.

## Technical notes

This project has no Node.js dependencies, backend, analytics or database. The contact section uses a `mailto:` link. Google Fonts are loaded from Google Fonts; the site otherwise uses local assets.
