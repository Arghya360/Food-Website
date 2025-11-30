# Food Website (Arghya Demo)

A responsive restaurant/food website template built with plain HTML, CSS and JavaScript. This repo contains a front-end demo named "Arghya" — a static site showcasing menu, gallery, team, testimonials, blog and booking sections.

**Project Overview**
- **Name:** Food Website (Arghya demo)
- **Description:** Static landing/site template for a restaurant with a responsive layout, image galleries, sliders, menu filtering and simple UI interactions.
- **Author / Copyright:** Shown in site footer as `Arghya` (2025).

**How to Open / Preview**
- **Option 1 (quick):** Open `index.html` directly in your browser.
- **Option 2 (recommended for correct asset loading):** Serve the folder with a simple HTTP server. In PowerShell run:

```powershell
# from project root
python -m http.server 8000; # requires Python installed
# or, using PowerShell built-in (for quick dev preview) if Python isn't available:
Start-Process "msedge" "$(Resolve-Path index.html)"; # opens index.html in Edge
```
- **Option 3:** Use VS Code and the Live Server extension to preview and auto-reload.

**Live Features / Pages**
- Home/hero banner with parallax shapes and call-to-action
- About section with video lightbox
- Filterable menu (MixItUp) and dish cards
- Gallery and table booking slider (Swiper + Fancybox)
- Team/chefs carousel, testimonials, FAQ and blog snippets
- Contact section and footer with open hours/links

**Tech Stack / Libraries Included**
- Core: `HTML`, `CSS`, `JavaScript`
- Utilities & UI libs included in `assets/js` and `assets/css`:
  - **Bootstrap:** `assets/css/bootstrap.min.css`, `assets/js/bootstrap.min.js`
  - **jQuery:** `assets/js/jquery-3.5.1.min.js`
  - **Swiper:** `assets/css/swiper-bundle.min.css`, `assets/js/swiper-bundle.min.js`
  - **Fancybox:** `assets/css/jquery.fancybox.min.css`, `assets/js/jquery.fancybox.min.js`
  - **MixItUp:** `assets/js/jquery.mixitup.min.js` (menu filtering)
  - **GSAP / ScrollTrigger:** `assets/js/gsap.min.js`, `assets/js/ScrollTrigger.min.js`, `assets/js/ScrollToPlugin.min.js`
  - **Parallax:** `assets/js/parallax.min.js`
  - **Font icons:** Unicons via CDN plus `assets/js/font-awesome.min.js`

**Project File Map (key files)**
- `index.html` — main site HTML
- `style.css` — custom styles
- `main.js` — site JS (initialization + custom behaviors)
- `logo.png` — header/footer logo
- `README.md` — this file
- `.vscode/` — local editor settings (if present)

Assets (selected)
- `assets/css/`
  - `bootstrap.min.css`
  - `jquery.fancybox.min.css`
  - `swiper-bundle.min.css`
- `assets/js/` (selected)
  - `jquery-3.5.1.min.js`, `bootstrap.min.js`, `popper.min.js`
  - `swiper-bundle.min.js`, `jquery.fancybox.min.js`, `jquery.mixitup.min.js`
  - `gsap.min.js`, `ScrollTrigger.min.js`, `ScrollToPlugin.min.js`, `parallax.min.js`
- `assets/images/` includes many images used in the demo (brands, chefs, dishes, testimonials, blog images, background shapes, and `video.mp4`).

**Notes & Tips**
- Some image filenames contain spaces or escaped characters (e.g., `ar 1.jpg`, `about 1.jpg`). These work in the demo but consider renaming to hyphen/underscore-based names for production.
- For development, use the browser console to see any missing asset 404s and fix paths if needed.
- The demo is static — there is no back-end. Booking, search, and forms are placeholders (they use `#` or `action="#"`).

**Suggested Next Steps**
- Replace placeholder text and sample images with real content.
- Normalize image names (remove spaces) and update references in `index.html`/CSS.
- Hook up a real contact/booking endpoint if you want form submissions to work.
- Minify and bundle CSS/JS for production, or migrate to a build toolchain if you plan to maintain the project.

**License**
- This template has no license file in the repo. Add a `LICENSE` file if you want to set reuse permissions.

**Contact / Credits**
- Created as a demo static site (template). For edits, open the repository in your editor and modify `index.html`, `style.css`, and `main.js`.

---

If you want, I can:
- Rename image files to remove spaces and update references.
- Generate a shorter contributor-friendly README with badges and usage commands.
- Initialize a simple `package.json` and add a dev server script (e.g., using `live-server` or `http-server`).

Tell me which of the above you'd like me to do next.