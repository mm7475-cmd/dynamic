# دايناميك | Dynamic

A study planner for university students, in Arabic and English. Static site: no account, no server, no tracking. Everything a visitor types stays in their own browser.

## What is in it

Six sections: مين يشرح (who explains a subject), التذكير (deadlines and reminders), الجدول (your week), المذاكرة (day-by-day study plan), اختبار (a quick quiz), من الملف (upload a lecture PDF and find who explains it).

The app opens empty for every visitor. There is no preloaded data of any kind.

## Publishing on GitHub Pages

1. Create a new public repository, e.g. `dynamic`.
2. Put the contents of this folder at the repository root: `index.html` at the top level, `assets/` next to it.
3. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)` → Save.
4. After a minute the site is live at `https://<username>.github.io/<repo>/`.

`.nojekyll` is included so GitHub serves the files exactly as they are.

## Updating

Replace `index.html`, `favicon.svg` and `assets/` with a new build and commit. Paths stay the same, so the link stays the same.
