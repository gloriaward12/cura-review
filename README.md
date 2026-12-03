# Cura Review

The publication, issue by issue. A static site — no framework, no build step.
Vercel serves the files as they are.

## Layout

```
index.html              the archive
december-2026/          Issue 08
  index.html            the issue
  cover.webp            cover artwork
```

Each issue is a folder named for its month, so the URL reads
`review.cura-consulting.com/december-2026`.

## Adding an issue

1. Copy the previous issue's folder and rename it for the new month.
2. Replace the content and the cover image.
3. Add a card for it at the top of the issue list in `index.html`.
4. Commit and push. Vercel deploys on push.

## Standards

Carried over from the print edition and worth keeping:

- Cite the filing, the audit, the work plan or the governing instrument —
  not the coverage of it. Every primary source is a live link.
- Figures are HTML, not images. A raster diagram is unreadable on a phone,
  which is the whole reason this site exists.
- Cover artwork is decorative. All text stays as text, over a scrim.
- Keep cover images under ~250KB. Resize to 1400px wide and save as WebP.
