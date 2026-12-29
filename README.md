<<<<<<< HEAD
# Rishi — Personal Portfolio

A clean, responsive personal portfolio for Manirishi (Rishi), a B.Tech Information Technology student at MGIT, Hyderabad. The site presents his education, programming background, interest in networking and cloud computing, current AWS learning journey, and goal of becoming a Cloud Engineer.

The portfolio is intentionally built with plain HTML, CSS and JavaScript so it can be opened, understood and customised without a build setup.

## Features

- Premium, responsive single-page layout for desktop, tablet and mobile
- Introduction, about, education, skills, projects, learning interests and career-goal sections
- CSS-only cloud/networking inspired decorative artwork (no photo or image assets)
- Light and dark themes with the visitor's selection saved in browser local storage
- Responsive mobile navigation
- Smooth in-page navigation and subtle scroll-reveal effects
- Keyboard-visible focus styles and reduced-motion support
- No framework, external font, image, library, backend, database or API dependency

## Technologies used

- **HTML5** — semantic page structure
- **CSS3** — layout, responsive breakpoints, themes, gradients, transitions and decorative artwork
- **Vanilla JavaScript** — theme toggle, mobile navigation, current year and reveal-on-scroll interaction

## Project file structure

```text
rishi-portfolio/
├── index.html
└── README.md
```

## Run locally

1. Download or clone this project.
2. Open the project folder.
3. Double-click `index.html`, or right-click it and choose your preferred browser.
4. No installation, terminal command or local server is required.

## Customise the website

Open `index.html` in a text editor such as VS Code or Notepad.

### 1. Update your identity and introduction

Search for `Rishi`, `Manirishi`, and the introduction text. Update the hero, About section, page title and footer with your preferred wording.

### 2. Update colours

At the top of the `<style>` section, edit the CSS variables inside `:root`:

```css
:root {
  --bg: #0b1220;
  --surface: #111c2e;
  --text: #edf3fb;
  --muted: #a8b6c9;
  --accent: #73e0c1;
  --accent-2: #82aaff;
}
```

The `[data-theme="light"]` block contains the matching light-theme colours. Update both sets if you want the two themes to remain coordinated.

### 3. Update skills and projects

Edit the text and tags in the **Technical skills** and **Featured project** sections. Only list tools you have actually used and projects you have genuinely started or completed. The second project card is explicitly marked as a future learning idea, not a completed project.

### 4. Add social and contact links

No GitHub, LinkedIn or public email address was supplied, so the current page intentionally does not show social profile links or an email address. When you have a public contact email, replace the contact action with a real address, for example:

```html
<a class="button primary" href="mailto:you@example.com">Email me</a>
```

Only add GitHub or LinkedIn buttons after you have the correct profile URLs. Do not leave placeholder URLs in the live site.

### 5. Change navigation

When adding or removing a section, update the matching navigation link and section `id` so they stay in sync.

## Publish using GitHub Pages

1. Sign in to GitHub and create a new repository, for example `rishi-portfolio`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The Pages section will show the live URL when it is ready.

## Deploy using Vercel

1. Sign in to [Vercel](https://vercel.com/) using your preferred account.
2. Import the GitHub repository containing `index.html` and `README.md`, or use Vercel's supported project upload flow.
3. For a plain static HTML site, no framework preset or build command is required. Leave the build command empty when the setup allows it.
4. Set the output directory to the project root (`.`) if Vercel asks for one.
5. Deploy the project. Vercel will provide a deployment URL after the deployment completes.

The project is a static site and can be deployed directly; it does not need a backend or build step. This README does not imply that the site has already been deployed.

## Notes

- The site uses browser local storage only to remember the selected theme. If local storage is unavailable, the theme toggle still works for the current page session.
- The portfolio content is based on the information provided. It does not claim internships, certifications, awards, grades, professional experience or completed AWS projects.
=======
# my-portfolio
Hey everyone this is my first portfolio in my github repository
and i am looking for new new projcts to solve
>>>>>>> b01a2089b8664fc814435d4423f93f7496ab3876
