# Mahbub Al Hasan — Personal Portfolio

A responsive, single-page portfolio built with plain HTML, CSS and vanilla JavaScript. No package installation or build step is required. All photographs are stored locally in `assets/`.

## Project files

- `index.html` — page content and structure
- `style.css` — responsive styling
- `script.js` — mobile navigation and current-year footer
- `assets/` — portfolio photographs and the supplied nominee-profile screenshot
- `favicon.svg` — browser tab icon
- `vercel.json` — small Vercel URL configuration

## Preview on your computer

Open `index.html` in a browser. For a local server, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Upload to GitHub

1. Extract the ZIP file on your computer.
2. Sign in to GitHub and create a new repository, for example `mahbub-al-hasan-portfolio`.
3. Open the new repository and choose **Add file → Upload files**.
4. Upload the *contents* of the extracted project folder. Make sure `index.html`, `style.css`, `script.js`, `vercel.json`, `favicon.svg`, `.gitignore`, `README.md` and the complete `assets` folder are at the repository's top level. Do not upload only the ZIP file.
5. Commit the files to the `main` branch.

GitHub's upload guide: https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository

## Deploy on Vercel from GitHub

1. Sign in to Vercel and choose **Add New → Project**.
2. Connect GitHub if prompted, then import `mahbub-al-hasan-portfolio`.
3. Set **Root Directory** to `./` (the repository root).
4. Choose **Other** as the Framework Preset.
5. This is a static site, so there is no build command. In Build & Development Settings, enable the Build Command override and leave the command empty. With the `Other` preset and no `public` folder, Vercel serves the files from the repository root.
6. Deploy. Vercel will provide a public `*.vercel.app` address.

Vercel's current guides:
- Git deployment: https://vercel.com/docs/git
- Build settings for static sites: https://vercel.com/docs/builds/configure-a-build

## Updating the site later

Edit the relevant HTML/CSS/JS or replace photographs in `assets/`, keeping the file names or updating the matching `src` paths in `index.html`. Commit and push the changes to GitHub. Vercel will automatically create a new deployment when the connected production branch is updated.

## Review before making the site public

- Confirm the spelling and wording of all roles, awards, nomination details and dates.
- Add the medical college/university name and current academic details when ready.
- Confirm the nominee screenshot and all community photographs are appropriate to publish publicly, including permission from people shown where needed.
- Consider whether you want your email address and age-at-nomination detail displayed publicly.
- The image in the recognition section is the profile screenshot supplied for this portfolio; it is presented as a reference image, not a live external embed.

## Technical notes

This project has no Node.js dependencies, backend, form processing, analytics or database. The contact section uses a `mailto:` link. Google Fonts are loaded from Google Fonts; the page otherwise uses local assets.
