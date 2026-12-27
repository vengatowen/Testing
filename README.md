# Smart Yugam Academy — Static Website

A responsive, multi-page HTML/CSS/JavaScript website designed for **Smart Yugam Academy's college training and institutional programs**.

## Pages
- `index.html` — Home
- `about.html` — About the academy
- `programs.html` — College training areas
- `approach.html` — Training delivery approach
- `contact.html` — Institutional enquiries

## Run locally
Open `index.html` in a browser. No build step or server is required.

## Publish free on GitHub Pages
1. Create a new GitHub repository (for example, `smart-yugam-academy`).
2. Upload the contents of this folder to the repository root. Ensure `index.html` is at the root, not inside another nested folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site will be available at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Before publishing
- Confirm the training descriptions, brand wording and program list.
- Add a direct business email and phone number if you want them displayed. The conversation history contained `smartyugam.com` but no confirmed phone number or email, so the website uses the official website link rather than inventing contact details.
- The contact page currently links to the official website; it does not submit form data. GitHub Pages is static hosting and does not provide a form-processing backend by itself.

## Design features
- Responsive layout for desktop, tablet and mobile
- Sticky navigation and mobile menu
- Hover lift effects on cards and buttons
- Scroll-friendly page sections and entrance animations
- Three custom-generated training/classroom images stored locally in `assets/`
- No paid libraries, build tools or backend dependencies
