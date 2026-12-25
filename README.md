# Status of Pumped Storage Development in India
National PSP Development Intelligence Dashboard — December 2026 report snapshot
Prepared by Abhijeet Patil

## Source reports included
- `CEA report.pdf` extracted to `cea_data.json` (9-page report text plus category summary)
- `EC Tracker.xlsx` source dataset embedded as `ec_data.json` (10,217 proposals; original fields/status values preserved)
- `FC Tracker.xlsx` source dataset embedded as `fc_data.json` (31,717 proposals; original fields/status values preserved)

## Deploy (root files only)
All files are at repository root; no subdirectories:
- `index.html`
- `styles.css`
- `app.js`
- `cea_data.json`
- `ec_data.json`
- `fc_data.json`
- `README.md`

1. Upload these files to the root of a GitHub repository.
2. Import the repository into Vercel.
3. Framework preset: **Other**.
4. Build command: leave blank.
5. Output directory: `.` (root).
6. Deploy. The site loads its JSON data with fetch, so preview it via a local server or Vercel rather than opening index.html with file://.

## Dashboard functionality
- CEA capacity/status and classification dashboard with December 2026 report summary.
- EC and FC complete trackers with source status classifications, interactive charts, status/state/proponent views, searchable tables.
- Excel download for full dashboard, filtered tracker, CEA summary and report page text.
- PNG download for individual graphs.
- Search and filters; report import/refresh for EC and FC Excel/CSV in browser.
- CEA report PDF is represented by extracted page text and verified category summary; uploading a new PDF does not auto-extract tables.

## Data integrity / limitations
CEA report summary values are transcribed from the supplied PDF page 1. The EC and FC data files preserve the supplied tracker rows and column names. The integrated register shows PSP-related proposal-name matches in EC/FC, not a fully validated unique-project join. Capacity and DPR status are not guessed from the clearance trackers. To make a rigorous project-wise unified register, establish a verified project master key and map proposal numbers/names to CEA entries. Filters and charts over the EC/FC trackers are proposal-level counts; the trackers include non-PSP proposals too, so use PSP-specific keyword filtering/validated mapping when presenting PSP-only totals.
