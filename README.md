# Academic Personal Website Template

A minimal, elegant academic personal website built with pure HTML & CSS. No frameworks, no build tools — just clean, fast static pages ready to deploy on GitHub Pages.

**Live Demo:** [jialing-wu.github.io](https://jialing-wu.github.io)

![Preview](assets/images/proj-1.jpg)

---

## Features

- **6 pages** — Bio, Background, Publications, Teaching, Projects, Resources
- **Responsive** — Mobile hamburger menu, adaptive grid layouts
- **Fast** — Pure HTML/CSS, no JavaScript frameworks, minimal dependencies
- **Elegant typography** — Cormorant Garamond + EB Garamond + IBM Plex Sans
- **Dark news bar** — Highlight recent achievements on the home page
- **Publication list** — Grouped by year with paper/slides/award badges
- **Project cards** — Thumbnail images with team and funding metadata
- **Teaching cards** — Course thumbnails with syllabus links
- **Resource cards** — External links with preview images
- **Back-to-top button** — Appears on scroll
- **Favicon** — Auto-generated initials icon
- **Open Graph meta tags** — Social media preview support

---

## Quick Start

### 1. Use this template

Click **"Use this template"** on GitHub (or fork this repo), then rename it to `yourusername.github.io`.

### 2. Enable GitHub Pages

Go to **Settings → Pages → Source** → select `main` branch → Save.

Your site will be live at `https://yourusername.github.io` within a few minutes.

### 3. Customize your content

Edit the HTML files directly — no build step needed. Here's what to change:

| File | What to edit |
|------|-------------|
| `index.html` | Your name, bio, photo, education, research areas, news |
| `background.html` | Education timeline, research & industry experience, awards |
| `publications.html` | Your papers grouped by year, with links and badges |
| `teaching.html` | Courses you've taught, with thumbnails and links |
| `projects.html` | Funded projects with team info and descriptions |
| `resources.html` | External links useful to your community |
| `style.css` | Colors, fonts, spacing (see Customization below) |

### 4. Replace images

| Image | Size | Purpose |
|-------|------|---------|
| `assets/images/photo.jpg` | ~800×1200px | Your portrait photo |
| `assets/images/teach-*.jpg` | 840×300px | Teaching course thumbnails |
| `assets/images/proj-*.jpg` | 840×300px | Project thumbnails |
| `assets/images/res-*.jpg` | 840×300px | Resource link thumbnails |
| `favicon.ico` | 32×32px | Browser tab icon |
| `apple-touch-icon.png` | 180×180px | Mobile bookmark icon |

### 5. Add your CV

Place your CV PDF in `assets/docs/CV.pdf` and update the link in `index.html`.

---

## Customization

### Colors

Edit the CSS variables at the top of `style.css`:

```css
:root {
  --paper: #F8F4EC;     /* Page background */
  --red: #B5372A;       /* Accent color (links, highlights) */
  --gold: #C2993D;      /* Secondary accent (dates, labels) */
  --ink: #1E180F;       /* Primary text color */
  --ink-faded: #6B5F4F; /* Secondary text */
}
```

### Fonts

The template uses three Google Fonts families. To change them, update both the `<link>` tag in each HTML file and the `--display`, `--body`, `--sans` variables in `style.css`.

### Adding/Removing Pages

1. Create or delete the HTML file
2. Update the `<ul class="nav-links">` in every remaining HTML file
3. That's it — no config files or routing needed

---

## File Structure

```
├── index.html          # Home / Bio page
├── background.html     # CV / Timeline page
├── publications.html   # Publications list
├── teaching.html       # Teaching experience
├── projects.html       # Research projects
├── resources.html      # External links
├── style.css           # All styles (single file)
├── favicon.ico         # Browser icon
├── apple-touch-icon.png
├── .gitignore
├── assets/
│   ├── images/         # Photos and thumbnails
│   ├── docs/           # CV and documents
│   └── slides/         # Presentation files
└── README.md
```

---

## Credits

Designed by [Jialing Wu](https://jialing-wu.github.io). Built with pure HTML & CSS.

## License

MIT — free to use, modify, and share. A link back to the original is appreciated but not required.
