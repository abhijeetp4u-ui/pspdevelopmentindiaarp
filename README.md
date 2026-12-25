PSP India National Development Intelligence Dashboard
Prepared by Abhijeet Patil

ROOT FILES ONLY — no subdirectories.
Deploy: upload all files to GitHub repository root, connect repository in Vercel.
Vercel settings: Framework Preset Other; Build Command blank; Output Directory . ; deploy.
This version embeds report workbook contents into three data JS files, so it does not use fetch() for data and can open as file:// as well as hosted static website.
Features: CEA/EC/FC workbook sheet summaries, all source rows, search/filter by source, Excel exports of each workbook and filtered register, graph PNG download, browser-side workbook refresh.
Note: data is presented as source-register rows. It intentionally does not fabricate an integrated joined project record, status/capacity cross-matching, or state/developer aggregations where the source workbook structure must be interpreted and validated. For full semantic dashboards, project fields and status columns should be mapped to the actual tracker schema.
