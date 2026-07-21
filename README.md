# Curious Bloom Lab

A single-page static website for Curious Bloom Lab — programs, upcoming events,
and contact information for families near Walnut Creek.

## Files

- `index.html` — main page content, following the section order hero, short
  introduction, programs, photo gallery, upcoming events, why Curious Bloom
  Lab, about Ning, contact. Every button only jumps to a section on the same
  page (no forms, no mailing-list signup, no Facebook link, no external event
  links). Event cards are marked with an HTML comment
  (`<!-- SAMPLE EVENT CONTENT ... -->`) noting the dates are placeholders.
- `index_alt.html` — an alternate, more concise layout variant (Upcoming
  Events placed right after the hero, no "Why Curious Bloom Lab" section).
- `index_alt2.html` — a variant with a photo collage section (hero, programs,
  photo collage, upcoming events, why Curious Bloom Lab, about Ning, contact).
- All three pages share `styles.css` and the same `images/` folder.
- `styles.css` — layout and visual styling, shared by all three HTML pages
- `images/` — all site images (see below)

## Local preview

Open `index.html`, `index_alt.html`, or `index_alt2.html` in a browser, or use
the VS Code Live Server extension (right-click the file → "Open with Live
Server").

## Where things live

- **Upcoming events**: the `#events` section.
  - In `index.html` and `index_alt2.html`, each card currently says "Date to
    be announced" — update the `.event-date` text once a date is confirmed.
  - In `index_alt.html`, the events use sample placeholder dates/times (e.g.
    "Saturday, August 15 · 10:00 AM") — **replace all sample dates, times,
    locations, and descriptions before launch.**
- **Contact email**: search for `curiousbloomlab@gmail.com`. It appears in
  the final contact section of all three pages as a `mailto:` link. If you
  ever need to change it, update it in each HTML file.
- **Programs**: the `#programs` section (`.program-grid` cards).
- **About Ning**: the `#about` section.
- **Last updated timestamp**: the `.footer-updated` line near the bottom of
  `index.html`. It is intentionally static; update its visible text and
  machine-readable `datetime` value when publishing a new version.

## Images

All images live in `images/`. The site uses:

- `bubble-painting.webp` — hero image
- `little-circle-use-first.webp` — alternate short introduction photo
- `cutting-strawberries.webp`, `foam-machine.webp`, `little-helper.webp`,
  `mystery-box.webp` — photo gallery (`index.html` and `index_alt2.html`)
- `littlecircle.webp` — small thumbnail on the Mandarin Little Circle event
  card (`index_alt2.html`)
- `little-circle-professional.webp` — short introduction and About Ning section
  in `index.html`, and About Ning in the alternate pages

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
3. Update the matching `src`, `alt`, `width`, and `height` in whichever HTML
   file(s) use that image.

## Publish updates

```bash
git add .
git commit -m "Update website"
git push
```

Cloudflare Pages will redeploy automatically after each push.
