# CS Septic & Services — Website

One-page marketing site for a local septic contractor. Plain HTML, CSS and JavaScript: no build step, no framework.

## Run it locally
1. Open this folder in VS Code.
2. Install the **Live Server** extension (Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server**.

Or just double-click `index.html` to open it in your browser.

## Structure
```
cs-septic/
├── index.html          # all page content
├── css/styles.css      # design tokens (top of file), layout, animations
├── js/main.js          # scroll reveals, mobile menu, count-ups, form
└── assets/img/         # logo + favicon
```

## Editing
- **Colors / radius / width:** the `:root` variables at the top of `css/styles.css`.
- **Phone number:** search for `555` and replace everywhere (links use `tel:+15550100123`).
- **Photos:** currently free Unsplash images loaded from their CDN. Swap for the client's own job photos in `assets/img/` and update the `src` attributes.
- **Animations:** elements with `data-reveal` fade up on scroll (`data-reveal="left"`, `"right"`, `"zoom"` for variants; `style="--d:.1s"` adds a delay). All motion is disabled for visitors with "reduce motion" turned on.

## Before launch
- [ ] Replace placeholder reviews, town names, hours and license number
- [ ] Connect the estimate form (Netlify Forms: add `data-netlify="true"` and `name="estimate"` to the `<form>`; or Formspree)
- [ ] Replace the fake phone number
- [ ] Add the client's real Google review link and Google Business Profile details

## Deploy
Drag the folder into Netlify (app.netlify.com → Add new site → Deploy manually), or push to GitHub and connect the repo. Then point the domain's DNS at Netlify.
