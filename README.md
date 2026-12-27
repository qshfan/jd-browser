# jd-browser

A read-only page for browsing the job postings that
[jd_hub](https://github.com/qshfan/jd_hub) collects from LinkedIn. It is static
HTML, CSS and JavaScript that reads the Supabase Data API from the browser: no
build step, no server code.

Live: https://qshfan.github.io/jd-browser/

## Run locally

```bash
cp config.example.js config.js   # then fill in the project URL and publishable key
python3 -m http.server 8765
# open http://127.0.0.1:8765/
```

## Deploy

Every push to `main` publishes the site to GitHub Pages
(`.github/workflows/pages.yml`). The workflow writes `config.js` from two
repository secrets, so neither value is in git:

- `SUPABASE_URL`, e.g. `https://<project-ref>.supabase.co`
- `SUPABASE_PUBLISHABLE_KEY`, the project's publishable key

The publishable key still reaches every visitor's browser; that is how the page
talks to Supabase. What protects the data is the database: the `anon` role can
only read the `api` schema.

## Data

- The page reads `api.jobs` and `api.search_jobs`, defined in jd_hub's
  `db/migrations/002_search_and_api.sql`, and `api.priority_companies`
  (`005_api_priority_companies.sql`). If those change, update `app.js` to match.
- Priority companies are rows in the Supabase table `jd.priority_companies`,
  matched to a job's company by name, ignoring case. "Which?" next to the
  checkbox lists them.
- The job list (without descriptions) is loaded once when the page opens. The
  search, posted, seniority and priority filters then run in the browser, so
  they apply instantly. Only the text search asks the database, once per
  distinct query. A description loads when its job is opened.
- Only jobs posted in the last 60 days are loaded (`RECENT_DAYS` in `app.js`).
  The cut-off keeps the first download at about 100 KB however large the table
  grows. The Posted dates still reach back to the oldest posting in the
  database: a range that starts before the cut-off (or has only an end date)
  loads the older jobs, once, and adds them to the list.
- `api` must be listed under Supabase > Settings > Data API > Exposed schemas.
- Filters and the open job are kept in the URL, so a copied link shows the same view.
- Jobs are listed by latest posting date first, so a reposted job comes back to
  the top and says "Reposted". `posted_at` is the latest date LinkedIn shows and
  `first_posted_at` the first; both, and `reposted`, come from jd_hub's
  `006_first_posted_at.sql`, which must be run before this page is deployed.
