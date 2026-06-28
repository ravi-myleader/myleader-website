# MY LEADER — Work in Progress Landing Page

A static holding page for myleader.in while the main website is under development.

## File Structure

```
myleader/
├── index.html              ← Main landing page
├── style.css               ← All styles (tokens, layout, responsive)
├── images/
│   └── parliament-silhouette.svg   ← Decorative background graphic
└── assets/
    └── (fonts loaded via Google Fonts CDN)
```

## How to Deploy

### Option 1 — GitHub Pages
1. Push this folder to a GitHub repository (e.g. `myleader-website`)
2. Go to **Settings → Pages → Branch: main / root**
3. Site will be live at `https://<your-org>.github.io/myleader-website/`

### Option 2 — Netlify Drop
1. Drag the `myleader/` folder to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Your site goes live in under 60 seconds with a random `.netlify.app` URL
3. Connect your custom domain under **Domain Settings**

### Option 3 — Any static host (Vercel, Firebase, cPanel)
Upload `index.html`, `style.css`, and the `images/` folder to the web root.

## Customisation

| What to change | Where |
|---|---|
| Stats numbers | `index.html` — `.stat-number` elements |
| Feature card descriptions | `index.html` — `.feature-desc` elements |
| Brand colors | `style.css` — `:root` CSS variables |
| Fonts | `index.html` `<head>` Google Fonts link + `style.css` `font-family` |

## Credits
Design based on MY LEADER brand identity.  
Built for Parianshi Software Solutions Pvt Ltd.
