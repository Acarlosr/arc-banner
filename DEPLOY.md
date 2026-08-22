# Deploy the banner maker (2 minutes)

`index.html` is a single self-contained file. The artwork is embedded, there are no
dependencies, no build step, no backend. Nothing the user uploads leaves their browser.

## Vercel (drag & drop)
1. Put `index.html` alone in a folder, e.g. `arc-banner/`
2. Go to vercel.com → **Add New… → Project → Deploy** (or drag the folder onto the dashboard)
3. Framework preset: **Other**. No build command, output directory = the folder.
4. Deploy → copy the URL, e.g. `https://arc-banner.vercel.app`

## Vercel (CLI)
```
mkdir arc-banner && cp index.html arc-banner/
cd arc-banner && npx vercel --prod
```

## Alternatives
- **GitHub Pages** — push `index.html` to a repo, Settings → Pages → deploy from main
- **Netlify Drop** — drag the folder onto app.netlify.com/drop, instant URL

## Paste into the contest form
Field: *"Provide a link to your banner design / template / custom GPT to customize the template"*
→ paste your deployed URL.

Optional note for the "Design description" field:

> Original illustrated template (SVG-based, 1500x500). The link opens a browser-based
> customizer: any community member can add their avatar, handle and chapter/flag and
> download their own banner instantly. Everything runs client-side, nothing is uploaded.
> The Arc logo is used unmodified per the Arc Partner Guidelines. The bottom-left corner
> is intentionally left empty, since the X profile picture overlaps that area.

## Test before submitting
- [ ] Open the URL on a phone and on a desktop
- [ ] Upload a photo — it should crop to the circle
- [ ] Type a long handle — the text should shrink to fit, not overflow
- [ ] Download — the file must be exactly 1500 x 500
