# Curious Bloom Lab

A single-page static website for Curious Bloom Lab — programs, upcoming events,
and contact information for families near Walnut Creek.

## Files

- `index.html` — all page content, organized into sections (hero, programs,
  photo collage, upcoming events, why Curious Bloom Lab, about Ning, contact)
- `styles.css` — layout and visual styling
- `images/` — all site images (see below)

## Local preview

Open `index.html` in a browser, or use the VS Code Live Server extension
(right-click `index.html` → "Open with Live Server").

## Where things live

- **Upcoming events**: the `#events` section in `index.html` (event cards).
  Each card currently says "Date to be announced" — update the `.event-date`
  text once a date is confirmed.
- **Contact email**: search `index.html` for `curiousbloomlab@gmail.com`. It
  appears in the final contact section as a `mailto:` link.
- **Programs**: the `#programs` section (`.program-grid` cards).
- **About Ning**: the `#about` section.

## Images

All images live in `images/`. The site uses:

- `bubble-painting.webp` — hero image
- `little-circle-use-first.webp` — short introduction section
- `welcome.webp` — supporting graphic under Programs
- `cutting-strawberries.webp`, `foam-machine.webp`, `little-helper.webp`,
  `mystery-box.webp` — photo collage
- `littlecircle.webp` — small thumbnail on the Mandarin Little Circle event
  card
- `little-circle-professional.webp` — About Ning section

Original source photos (HEIC/JPG) are kept in `images/` alongside the
converted WebP files in case a re-crop or re-export is needed later.

### Replacing an image

1. Add the new photo to `images/`.
2. Convert it to WebP (keeps file sizes small and pages fast):
   ```bash
   # from a HEIC or JPG source
   sips -s format jpeg -Z 1600 "source.heic" --out /tmp/source.jpg
   cwebp -q 82 /tmp/source.jpg -o images/new-name.webp
   ```
   (`cwebp` comes from Homebrew's `webp` package: `brew install webp`.)
3. Update the matching `src`, `alt`, `width`, and `height` in `index.html`.

## Publish updates

```bash
git add .
git commit -m "Update website"
git push
```

Cloudflare Pages will redeploy automatically after each push.
