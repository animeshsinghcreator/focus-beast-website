# Focus Beast — Official Website

A static, production-ready marketing website for **Focus Beast** (Ani Studios), built with plain HTML5, CSS3 and vanilla JavaScript — no frameworks, no build step, no backend, no paid services. Ready to host on **GitHub Pages** as-is.

```
(repo root)
├── index.html              Home — hero, features, screenshots, pricing, FAQ
├── features.html           Feature-by-feature breakdown
├── premium.html            Free vs Pro comparison, pricing, billing FAQ
├── support.html            Help center / FAQ
├── contact.html            Contact info + mailto-based form
├── privacy.html            Privacy Policy (verbatim, with sticky table of contents)
├── terms.html              Terms of Service (verbatim, with sticky table of contents)
├── refund.html             Refund Policy (verbatim, with sticky table of contents)
├── delete-account.html     Account deletion info + placeholder button
├── 404.html                Custom not-found page
├── manifest.json           Web app manifest (icons, theme color)
├── robots.txt
├── sitemap.xml
├── css/
│   └── style.css           Design system + every style, including animations
├── js/
│   └── main.js              Nav, carousel, lightbox, parallax, accordion, TOC scroll-spy
├── images/
│   ├── hero-illustration.webp    Cropped from your feature graphic, used in the hero
│   ├── feature-graphic.webp      Your original feature graphic, full size (spare)
│   ├── feature-graphic-sm.webp   Smaller version (spare)
│   ├── og-image.jpg              Social share preview image
│   └── screenshots/              Your 8 Play Store screenshots, optimized to WebP
└── favicon/
    ├── favicon.ico, icon.png, icon-512.png, icon-192.png, icon-180.png, icon-32.png, icon-16.png
```

Everything is plain, hand-editable HTML — open any `.html` file in a text editor and change the text directly. There is no template engine to run.

---

## 1. Put this on GitHub Pages

1. Create a new GitHub repository (e.g. `focus-beast-website`).
2. Upload **everything in this folder** to the root of that repository — `index.html`, `css/`, `js/`, `images/`, `favicon/`, all of it. `index.html` must end up at the repo root, not nested inside a subfolder.
3. Commit and push.
4. In your repository: **Settings → Pages**.
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
6. Choose branch `main`, folder `/ (root)`, then **Save**.
7. GitHub gives you a live URL like `https://yourusername.github.io/focus-beast-website/` within a minute or two.

## 2. Connect your own domain later

1. Buy a domain (e.g. `focusbeast.app`).
2. Create a file named exactly `CNAME` (no extension) at the repo root, containing just your domain:
   ```
   focusbeast.app
   ```
3. In your domain's DNS settings, add:
   - `A` records for `@` pointing to GitHub Pages: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - A `CNAME` record for `www` pointing to `yourusername.github.io`
4. In **Settings → Pages**, enter your custom domain and enable **Enforce HTTPS** once available.
5. **Update the placeholder domain baked into the site.** Every page uses `https://focusbeast.app` for its canonical URL and Open Graph/Twitter image tags, and `sitemap.xml`/`robots.txt` reference it too. Once your real domain is live, find-and-replace `https://focusbeast.app` with your actual domain across all `.html` files, `sitemap.xml`, and `robots.txt`.

## 3. Update screenshots

Screenshots live in `images/screenshots/` as optimized `.webp` files, and are used on both the home page carousel (with a click-to-zoom lightbox) and their matching section on the Features page:

| File | Used for |
|---|---|
| `screenshot-home.webp` | Beast Companion |
| `screenshot-focusing.webp` | Pomodoro Timer |
| `screenshot-app-blocking.webp` | Smart App Blocking |
| `screenshot-session-complete.webp` | Daily Focus Streaks |
| `screenshot-achievements.webp` | XP & Achievements |
| `screenshot-progress.webp` | Analytics |
| `screenshot-customize.webp` | Pomodoro Timer (secondary) |
| `screenshot-hardcore.webp` | Hardcore Mode |

To replace one: export your new Play Store screenshot, convert it to `.webp`, and **overwrite the file with the same name** — every page referencing it updates automatically. Keep the portrait aspect ratio so it fits the phone-frame styling. Clicking any screenshot opens the built-in lightbox (arrow keys and Escape work too).

## 4. Replace legal pages

`privacy.html`, `terms.html`, and `refund.html` reproduce your documents in full, wrapped in `<h2>`/`<h3>`/`<p>`/`<ul>` tags inside a `<div class="legal-doc">`, with a sticky table of contents auto-built from every `<h2>` on the page. To update the wording:

1. Open the relevant file and find the `<div class="legal-doc">...</div>` block.
2. Edit the text directly. As long as your edits stay wrapped in `<h2>`, `<p>`, and `<ul>` tags, the table of contents and styling keep working automatically — you don't need to touch the sidebar.

## 5. Change colors later

Every color is a CSS variable defined once, at the top of `css/style.css`, inside `:root { ... }`:

```css
--bg: #0b0b0b;               /* page background */
--surface: #151515;          /* card background */
--accent: #ff8c00;           /* primary accent (orange) */
--accent-light: #f5a623;     /* secondary accent */
--text-primary: #ffffff;     /* main text */
--text-secondary: #b5b5b5;   /* muted body text */
--border: #2a2a2a;           /* card/section borders */
```

Change `--accent` and `--accent-light` to re-theme the whole site — buttons, gradients, the hero's floating blobs, and links all reference these two variables.

## 6. Fill in the two intentional placeholders

- **Testimonials** (home page): three "Coming soon" cards, clearly marked as placeholders rather than invented reviews. Replace them with real quotes once you have some.
- **Delete Account button** (`delete-account.html`): points to `href="#"` and shows a friendly placeholder message when clicked. Once your Google Form is ready, open `delete-account.html`, find:
  ```html
  <!-- TODO: Replace href="#" below with your Google Form link once it's ready -->
  <a class="btn btn--primary btn--lg" href="#" id="delete-account-btn">
  ```
  and swap in your form's URL.

## 7. Pricing

Pricing is set to your real plans: **Weekly ₹29, Monthly ₹69, Yearly ₹399** (Yearly highlighted as best value), shown on both the home page and `premium.html`. To change a price later, edit the number directly inside the `pricing-card__price` blocks in `index.html` and `premium.html`.

## 8. Contact emails

The provided legal documents use two support addresses (`support@focusbeast.app` in the Terms of Service, `focusbeast.app@gmail.com` in the Privacy Policy and Refund Policy). The Contact and Support pages list both, with `support@focusbeast.app` as primary. Update `contact.html`, `support.html`, and the `mailto:` links in `premium.html` if you'd like a single canonical address.

## 9. What's already built in

- **Design**: dark, premium theme with the exact palette requested (`#0B0B0B` background, `#151515` cards, `#FF8C00`/`#F5A623` orange accents, `#2A2A2A` borders), Montserrat headings + Inter body text.
- **Animation**: floating gradient blobs in the hero, subtle scroll parallax on the hero illustration, scroll-triggered fade/slide reveals throughout, hover-lift on every card, animated gradient text, smooth scrolling. All animation respects `prefers-reduced-motion`.
- **Screenshot gallery**: hover-animated cards with a full click-to-zoom lightbox (keyboard accessible: arrows to navigate, Escape to close).
- **Legal pages**: sticky, auto-generated table of contents alongside the full verbatim policy text.
- **Performance**: all screenshots compressed to WebP (25–45 KB each, ~1.6 MB total site), images lazy-loaded below the fold, hero image preloaded for fast first paint, no unnecessary JavaScript.
- **SEO**: unique title/description per page, canonical URLs, Open Graph + Twitter Card tags, `SoftwareApplication` structured data, `sitemap.xml`, `robots.txt`, and `manifest.json`.
- **Accessibility**: one `<h1>` per page with proper heading hierarchy, alt text on every image, visible keyboard focus states, `aria-label`s on icon-only buttons, semantic HTML throughout.

## 10. Local preview before pushing

No build tools required. From inside this folder, run:

```bash
python3 -m http.server 8000
```

then open `http://localhost:8000` in your browser.

---

Built for **Focus Beast** by Ani Studios — Your Focus. Your Beast. Your Rules.
