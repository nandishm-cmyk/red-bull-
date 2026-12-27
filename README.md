# Red Bull-inspired multi-page website

A responsive, GitHub Pages-ready static website concept with four pages, a shared navigation system, custom styling, hover interactions, scroll reveals, and local image assets.

> **Brand note:** This is an unofficial fan-made concept for demonstration purposes. Red Bull and related marks belong to their respective owner. This website is not affiliated with, sponsored by, or endorsed by Red Bull. Replace brand assets and wording with materials you are authorized to use before commercial publication.

## Pages

- `index.html` — Home / landing page
- `about.html` — Our Story
- `experiences.html` — Experiences
- `contact.html` — Contact details and a mail-app contact form

## Included interactions and animation

- Hover underline animation in the navigation
- Hover lift, shadow and image zoom on feature cards
- Animated hero background drift
- Scroll-in reveal animation for content sections
- Responsive mobile navigation menu
- Reduced-motion accessibility support

## Contact details entered

- Address: Nandish, Gadag
- Phone: +91 91488 98400
- Email: `raghavendrapunekar2gemail.com` (entered exactly as supplied)

**Please check the email address before publishing.** As provided, it does not contain an `@` symbol, so it may not be a valid email address. Update it in `contact.html` and in `assets/js/main.js` if necessary.

## Run the site on your computer

1. Download the ZIP file and extract the `redbull-energy-site` folder.
2. Open `index.html` in a web browser to preview the site.
3. For a local web-server preview, open a terminal in this folder and run:

   ```bash
   python -m http.server 8000
   ```

4. Visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new repository, for example `redbull-energy-site`.
2. Upload the **contents** of this folder to the repository root (so `index.html` is at the top level, not inside an extra nested folder).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.
6. GitHub will publish the website and show its Pages URL in the same settings section. It may take a few minutes for the first deployment.

For a personal GitHub Pages site, the repository is typically named `YOUR-USERNAME.github.io`. For a project site, the URL is typically `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Update the website

- Edit text and page content in the four `.html` files.
- Change colours, layouts and animation in `assets/css/styles.css`.
- Update navigation and contact form behavior in `assets/js/main.js`.
- Replace the hero image at `assets/images/alpine-action-hero.png` with an image you have permission to use, keeping the same filename or updating its references in the CSS and HTML.

## Download / folder guide

- Keep all four HTML pages and the `assets` folder together.
- Do not move `styles.css`, `main.js`, or the image files unless you also update their paths in the HTML/CSS.
- The ZIP contains the full website source and can be extracted on Windows, macOS or Linux.
