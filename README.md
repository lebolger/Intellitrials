# Intellitrials

## Clinical trials dashboard

Run the local server from the repository root:

```powershell
python trial_db_server.py
```

Open [http://127.0.0.1:8000/dashboards/ctg.html](http://127.0.0.1:8000/dashboards/ctg.html). The dashboard reads its saved trials from `data/clinical_trials.db`. Use **Refresh** to fetch the current industry-sponsored interventional trials from ClinicalTrials.gov and update the database. The first run with an empty database also performs an initial fetch.

The server provides `GET /api/trials` for saved trial records and `POST /api/trials/refresh` to update them. To perform a refresh without opening the dashboard, run:

```powershell
python data/build_trials_db.py
```

When hosted as a static GitHub Pages site, the dashboard fetches ClinicalTrials.gov directly instead of calling the local database server. Mobile browsers load at most 5,000 trials whose status is not Completed or Terminated, to reduce memory use; desktop browsers load at most 50,000.

## What I'm Reading dashboard

The [What I'm Reading dashboard](dashboards/what-im-reading.html) combines the supplied Zotero export and source materials into a de-duplicated reading list of 66 entries. Search and filter by date, source, and type, or sort by date added and publication date. The list is maintained locally in `dashboards/reading-list-data.js`; it does not sync automatically with Zotero.

Embed the compact version in another page after deployment:

```html
<iframe
  src="https://lebolger.github.io/Intellitrials/dashboards/what-im-reading.html?embed=1"
  title="What I'm Reading"
  width="100%"
  height="900"
  loading="lazy"
  style="border: 0; border-radius: 16px;"
></iframe>
```

## Repository layout

- `dashboards/` contains the standalone clinical-trial and FDA dashboard pages.
- `dashboards/what-im-reading.html` displays the searchable, filterable reading list.
- `dashboards/reading-list-data.js` contains the combined reading-list data.
- `data/` contains the local trials database and its builder.
- `docs/` contains supporting pages and presentation materials.
- `index.html` is the project landing page and links to the available pages.
