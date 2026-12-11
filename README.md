# LN₂ Cryogenic Parts Inventory

A searchable public inventory of electronic components with manufacturer datasheets, in-house and external cryogenic evidence, LN₂ functional status, and characterization status. The site is a static HTML/CSS/JavaScript application; the inventory lives in `dist/parts.json`, and linked reports and models are kept under `dist/`.

## Use the site

- Open `dist/index.html` through a static web server, or use the published GitHub Pages site once Pages is enabled.
- The page supports free-text search and filters for LN₂ status, part type, and project.
- Each part card shows its type, manufacturer, project, room status, LN₂ status, functional/characterization checklist, notes, and available datasheet, report, paper, or model links.
- Test reports are in `dist/reports/`; the BZX84-C2V7 SPICE model is in `dist/models/`.

For a local preview, run `python -m http.server 8000 --directory dist` and open `http://localhost:8000`.

## Update the inventory

Edit `dist/parts.json` to add or revise records. Keep IDs unique. Records can include `part`, `type`, `maker`, `projects`, `room`, `ln2`, `functional`, `characterized`, `notes`, `datasheets`, `reports`, `reportLabels`, `papers`, and `models`. Put new reports in `dist/reports/` and models in `dist/models/`; keep each linked filename and URL synchronized with the record. The front end supports multiple external papers per listing through the `papers` array.

The inventory distinguishes reported function from characterization. A status recorded from external literature is identified as such in the notes; it should not be read as an in-house test. Check each listing’s test scope and limitations before using a part in a new design.

## GitHub Pages deployment

The workflow in `.github/workflows/pages.yml` publishes the `dist/` directory to GitHub Pages after each push to `main` and can also be started manually. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

The existing ChatGPT-hosted inventory remains a separate deployment; GitHub Pages will have its own URL.
