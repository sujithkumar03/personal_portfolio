# Sujith Kumar – Portfolio

A static site: no build step, no dependencies.

## Files
- `index.html`  the whole portfolio (text, languages, colors, layout)
- `vercel.json` Vercel settings (optional, safe to keep)
- `photo.jpg`   your picture (add it yourself, see below)

## Edit
Open `index.html` and edit the block between
`EDIT YOUR PORTFOLIO HERE` and `END OF EDIT AREA`.
Photo: save your picture as `photo.jpg` next to `index.html`, then set `photo: "photo.jpg"`.
Colors: fill the `colors` line with hex values.
Languages: copy a block inside `TRANSLATIONS`, rename its key, translate.

## Deploy on Vercel (free Hobby plan)
1. Create a GitHub repo and upload these files (Add file > Upload files).
2. Go to vercel.com > Add New > Project > Import that repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click Deploy.
4. You get `your-project.vercel.app`. Every change you commit to GitHub redeploys automatically.

No GitHub? Install the CLI and run `npx vercel --prod` inside this folder.

## Custom domain
Vercel project > Settings > Domains > add your domain and follow the DNS steps.
