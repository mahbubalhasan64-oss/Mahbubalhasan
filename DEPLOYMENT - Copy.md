# Quick deployment checklist

## GitHub
- [ ] Extract the ZIP.
- [ ] Create a new GitHub repository.
- [ ] Upload all extracted project contents, not just the ZIP.
- [ ] Confirm `index.html` is visible at the repository root.
- [ ] Commit to `main`.

## Vercel
- [ ] Add New → Project → import the GitHub repository.
- [ ] Root Directory: `./`
- [ ] Framework Preset: `Other`
- [ ] Build Command: override enabled, field empty (no build step).
- [ ] Output Directory: leave the default; with no `public/` directory, the root is served.
- [ ] Click Deploy.

Future commits to the connected production branch trigger production deployments automatically.
