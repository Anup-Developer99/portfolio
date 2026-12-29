# Cyberbiotics.in — Anup Developer

A responsive portfolio for **Anup Yadav**, published under the website brand **Cyberbiotics.in** and creator identity **Anup Developer**.

> Ideas into intelligence. A hands-on journey through software, robotics, AI and experimental engineering.

## Preview

The site is a single-page portfolio with a dark forest-green visual system, warm editorial typography, ivory surfaces and orange accents.

## Features

### Experience and design
- Responsive desktop, tablet and mobile layouts.
- Fixed navigation with a mobile menu.
- Animated hero network canvas with a reduced-motion fallback.
- Scroll progress indicator, reveal-on-scroll transitions and back-to-top control.
- Project cards with category filters: all, robotics, software, computer vision and open source.
- Robotics lab gallery, developer introduction, working philosophy and technology overview.
- Custom Cyberbiotics creator branding and generated robotics-lab portrait/banner image slots.
- Responsive image layouts with original creator imagery alongside project photography.

### GitHub integration
- Loads up to six recent public repositories from the GitHub account at runtime.
- Excludes forked and archived repositories.
- Displays repository name, description, primary language, stars, forks and last-updated date.
- Provides a direct GitHub fallback if the API cannot be reached.

### Accessibility and metadata
- Semantic page landmarks and a skip-to-content link.
- Keyboard-visible focus styles and accessible filter button states.
- Descriptive image alternative text.
- Respects the user's reduced-motion preference.
- SEO description, Open Graph metadata, Twitter card metadata and an inline favicon.

## Run locally in VS Code

This is a static website. **Node.js, Python and package installation are not required.**

1. Install [Visual Studio Code](https://code.visualstudio.com/) if it is not already installed.
2. Clone the repository (Git must be installed):
   ```powershell
   cd "$HOME\Desktop"
   git clone https://github.com/Anup-Developer99/portfolio.git
   cd portfolio
   code .
   ```
3. In VS Code, open Extensions with `Ctrl+Shift+X`.
4. Install **Live Server** by Ritwick Dey.
5. Open `index.html`, right-click in the editor and select **Open with Live Server**.

The local preview normally opens at `http://127.0.0.1:5500/`.

Alternatively, open `index.html` directly in a modern browser. Live Server is recommended for a more convenient development workflow.

### If PowerShell says `git is not recognized`

Install [Git for Windows](https://git-scm.com/download/win), choose the installer option **Git from the command line and also from 3rd-party software**, then restart VS Code. Verify with:

```powershell
git --version
```

If the repository is already cloned, do not clone it again. Open the existing `portfolio` folder in VS Code.

## Publish with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**.
5. Save and wait for the Pages deployment workflow to complete.
6. Check the Pages section for the published URL.

GitHub Pages deployment has to be enabled in repository settings; a successful code commit alone does not mean the site is already live.

## Custom domain

To use `cyberbiotics.in`, first configure the domain's DNS records with your domain registrar, then add the domain under **Settings → Pages → Custom domain**. Follow the exact DNS values shown by GitHub for the repository and verify the domain before enabling HTTPS. Do not add guessed DNS records. GitHub Pages may create or update a `CNAME` file as part of this setup.

## Project structure

```text
portfolio/
├── assets/
│   ├── anup-cyberbiotics-banner.png   # Generated wide hero image (add this file)
│   └── anup-robotics-workbench.png    # Generated robotics-lab portrait (add this file)
├── index.html   # Complete site: markup, styles and browser-side JavaScript
└── README.md    # Setup, features and deployment documentation
```

## Customization notes

- The hero and developer sections reference two generated image assets in `assets/`. Add the supplied files using the exact names shown in the project structure; until then, those two image slots will be empty.
- Project-card and supporting lab images still include illustrative stock photography. Replace them with real project photographs as the hardware and builds are documented.
- The live repository panel needs an internet connection and uses the unauthenticated GitHub REST API, which has rate limits. If loading fails, use the all-repositories link on the page.
- The contact section currently links to GitHub. No email address has been published because no verified public contact email was supplied.
- The site uses Google Fonts when online and falls back to system fonts if they cannot load.
- This project has no build step, package manager or required runtime dependencies.

## Creator image assets

The portfolio uses two custom AI-generated visuals based on the supplied reference photos:

- `assets/anup-cyberbiotics-banner.png` — wide Cyberbiotics hero banner.
- `assets/anup-robotics-workbench.png` — developer portrait in a robotics lab.

Download the two generated images supplied in the project conversation, rename them exactly as above, and place them inside the repository's `assets` folder. Keep the image files in the repository so GitHub Pages can serve them. These are AI-generated interpretations, not original camera photographs.

## Technology

HTML5 · CSS3 · Vanilla JavaScript · GitHub REST API · Cloudflare Pages

---

© Cyberbiotics.in · Anup Developer

## Beginner-friendly code documentation

Want to customize the website? Start with **[CODE-GUIDE.md](./CODE-GUIDE.md)**. It explains the project files, theme colors, text and image changes, CSS, JavaScript interactions, accessibility and safe editing steps in beginner-friendly language.
