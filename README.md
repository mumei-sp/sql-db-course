# SQL × Databases — The Full Course

A four-part, mostly-interactive study site for SDE3+ database & SQL interviews.

| File | Part | What it is |
|------|------|-----------|
| `index.html` | Home | Landing hub linking everything |
| `sql-guide.html` | 01 | SQL language reference (basic → advanced) |
| `internals.html` | 02 | Interactive storage-engine internals (slotted pages, B+tree, WAL, MVCC…) + glossary |
| `distributed.html` | 03 | Interactive distributed systems (CAP, quorums, sharding, NoSQL, caching, isolation) |
| `workbook.html` | 04 | Graded SQL drills + design prompts with hidden solutions |

All pages are static HTML — no build step, no server needed. They cross-link via the bar
at the top of every page. The only external dependency is Google Fonts (loaded over the
network); everything else works offline.

---

## Publish to GitHub Pages (about 2 minutes)

1. **Create a repo** on GitHub, e.g. `sql-db-course` (public is simplest for free Pages).
2. **Add these files to the repo root.** Either:
   - drag-and-drop all files into the repo's web "Add file → Upload files" page, **or**
   - from this folder on your machine:
     ```bash
     git init
     git add .
     git commit -m "SQL & DB interview course"
     git branch -M main
     git remote add origin https://github.com/<your-username>/sql-db-course.git
     git push -u origin main
     ```
3. **Enable Pages:** repo → **Settings → Pages** → under *Build and deployment*, set
   **Source = Deploy from a branch**, **Branch = `main`**, **Folder = `/ (root)`** → **Save**.
4. Wait ~1 minute. Your site is live at:
   ```
   https://<your-username>.github.io/sql-db-course/
   ```
   `index.html` is served automatically as the home page.

### Notes
- Keep the file **names exactly as they are** — the cross-links between pages use these
  relative filenames (`sql-guide.html`, `internals.html`, `distributed.html`,
  `workbook.html`).
- If you put the files in a `/docs` folder instead of the root, choose **Folder = `/docs`**
  in step 3.
- Want a custom path or user-site (`<username>.github.io`)? Name the repo
  `<username>.github.io` and it'll serve at the root domain.

---

*The interactive diagrams are faithful mental models, deliberately simplified — built to
help you reason and answer, not to specify a production engine byte-for-byte.*
