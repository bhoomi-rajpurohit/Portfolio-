# Bhoomika M. Rajpurohit — Portfolio Website

A responsive, three-page portfolio website for the programming assignment:

- `index.html` — Home
- `resume.html` — Resume with a Print / Save PDF button
- `biodata.html` — Bio-data

## Run locally

No build tools or dependencies are needed. Open `index.html` in a browser, or run a local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Host on GitHub Pages

1. Create a new GitHub repository (for example, `bhoomika-portfolio`).
2. Upload the contents of this folder to the repository root. Keep the `assets` folder alongside the HTML files.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. GitHub Pages will publish the site and show its public URL on the Pages settings screen.

## Editing details

All visible profile information is based on the supplied resume screenshot. No phone number, email, address, date of birth, college name, or other personal details have been added because those details were not supplied. Update the HTML files if Bhoomika wants to include additional verified information.

The stylesheet imports DM Sans and Playfair Display from Google Fonts. If the site is viewed offline, the browser will use its local fallback fonts.
