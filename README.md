# Seeable — website

The landing page for **Seeable**, a free Figma plugin that checks designs against WCAG 2.2 and fixes issues in one click.

**Live site:** https://prakashdesignx.github.io/seeable/

## About Seeable

Seeable runs inside Figma and checks any frame for:

- **Text contrast** (1.4.3 / 1.4.6)
- **Non-text contrast** for borders and icons (1.4.11)
- **Use of colour** (1.4.1)
- **Small text** (1.4.4)
- **Touch target size** (2.5.8 / 2.5.5)
- **Alt text** for images (1.1.1)

It also includes a vision simulator, one-click fixes, a downloadable report and dark/light themes. It makes no network requests, needs no account, and every feature is free.

## Project structure

```
index.html        Single-page site (HTML, CSS and JS in one file)
assets/fonts/     Satoshi web fonts
assets/img/       Icon, screenshots, social preview image
assets/video/     Product demo video
```

There is no build step. Open `index.html` in a browser to preview it locally.

## Configuration

Two links are set at the bottom of `index.html`:

- `INSTALL_URL`: the plugin's Figma Community page
- `SUPPORT_URL`: where users report issues (this repository's Issues tab)

## Deployment

The site is served by GitHub Pages from the `main` branch (root folder). Any commit to `main` goes live within a minute or two.

## Support

Found a bug or have a suggestion? [Open an issue](https://github.com/prakashdesignx/seeable/issues).
