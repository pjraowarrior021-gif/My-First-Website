<div align="center">

<img src="docs/images/banner.png" alt="Pizza Place — my first static HTML & CSS website" width="100%" />

# Pizza Place

**My first static HTML & CSS website** — a simple landing page for a pizza restaurant featuring a menu, a featured pizza showcase, and an order link.

[![Live Site](https://img.shields.io/badge/Live_Site-Open_Site-E63946?style=for-the-badge&logo=githubpages&logoColor=white)](https://pjraowarrior021-gif.github.io/My-First-Website/)
[![HTML5](https://img.shields.io/badge/HTML5-Markup-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#files)
[![CSS3](https://img.shields.io/badge/CSS3-Styles-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#files)

[**Live Site**](https://pjraowarrior021-gif.github.io/My-First-Website/) · [Screenshots](#screenshots) · [Menu](#menu) · [Files](#files) · [Viewing Locally](#viewing-locally)

</div>

---

## Screenshots

<table>
  <tr>
    <td width="74%" valign="top">
      <a href="docs/images/desktop.png"><img src="docs/images/desktop.png" alt="Pizza Place landing page on desktop" width="100%" /></a>
    </td>
    <td width="26%" valign="top">
      <a href="docs/images/mobile.png"><img src="docs/images/mobile.png" alt="Pizza Place landing page on mobile" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td align="center"><sub><b>Desktop</b> — hero, menu and featured pizza</sub></td>
    <td align="center"><sub><b>Mobile</b> — responsive layout</sub></td>
  </tr>
</table>

## Menu

- Margherita
- Pepperoni
- Vegetarian
- Hawaiian

> "Pizza First. Questions later." — the **Order Now** button links to [pizzahut.co.in](https://pizzahut.co.in).

## Files

- `index.html` — Page markup with the menu (Margherita, Pepperoni, Vegetarian, Hawaiian), featured image, and order button
- `style.css` — Custom styling and layout
- `favicon.svg` — Site icon
- `p.jpeg`, `pizza-background.jpg` — Pizza imagery

## Viewing Locally

Open `index.html` directly in any web browser, or serve the folder with a local static server:

```bash
npx serve .
```

## PR Artifacts

Assessment requires Node.js 22+ and an authenticated GitHub CLI. Edit `pr-notes.md` with the change summary and reviewer focus. Omit `--publish` for the local preview at `out/assessment.md`; append it to publish:

```bash
node recipes/assessment.mjs OWNER/REPO PR_NUMBER pr-notes.md
node recipes/assessment.mjs OWNER/REPO PR_NUMBER pr-notes.md --publish
```

Visual Diff captures the static website at both PR commits. Install Playwright and Chromium once, then omit `--publish` for `out/visual-diff.html` or append it to publish:

```bash
npm install --prefix . --no-save --package-lock=false playwright@1.60.0
npx playwright install chromium
node recipes/visual-diff.mjs OWNER/REPO PR_NUMBER
node recipes/visual-diff.mjs OWNER/REPO PR_NUMBER --publish
```
