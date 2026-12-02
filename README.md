# Saint Nursery Set Builder – Prototype

Static, responsive prototype of the Delta Children Saint nursery set builder (Option A).

## Files

- `index.html` – the Option A prototype
- `support.js` – design-component runtime that renders the pages
- `vendor/` – React 18.3.1 (bundled locally, no CDN needed)
- `ds/delta-children/` – Delta Children design-system tokens and the Luxenta font
- `assets/img/` – product and room photography

## Publish on GitHub Pages

1. Push this folder's contents to the root of a repository (or a `docs/` folder).
2. In the repository: Settings → Pages → Source: "Deploy from a branch", pick the branch and folder.
3. Open `https://<user>.github.io/<repo>/`.

## Notes

- Must be served over http(s). Opening the files directly from disk (`file://`) may not render.
- Poppins and Hanken Grotesk load from Google Fonts; everything else is local.
- Prices marked as original (crossed out) and the "You save" amount are placeholder values for review.
