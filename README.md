# Dateline RH

Personal journalism archive of **Raza Hamdani** — field reporting, investigations, and dispatches from across Pakistan.

🔗 **Live site:** _add your GitHub Pages link here once published_

---

## About

Dateline RH is a free, classy, easy-to-update website for hosting articles written by Raza Hamdani, veteran Pakistani journalist and media leader based in Islamabad. Every article is displayed as a "wire dispatch" — stamped with its city and date, in the style of a press bureau report.

## How to add a new article

You don't need to know how to code. Just follow these steps:

1. Open the file **`articles.js`** in this repository
2. Click the **pencil (✏️) icon** at the top right to edit it
3. Copy one existing article entry (everything between `{` and `},`)
4. Paste it in and fill in your own details:

   | Field      | What to put |
   |------------|-------------|
   | `slug`     | A short unique ID, no spaces (e.g. `flood-coverage-sindh`) |
   | `title`    | Your headline |
   | `city`     | The dateline city (e.g. `QUETTA`) |
   | `date`     | Format: `"2026-06-24"` |
   | `category` | A short tag, e.g. `REPORTAGE`, `OPINION`, `ANALYSIS` |
   | `excerpt`  | A 1–2 sentence summary shown on the homepage card |
   | `readTime` | e.g. `"6 min read"` (optional) |
   | `body`     | Full article text — wrap each paragraph in `<p>...</p>` |

5. Scroll down and click **Commit changes**
6. Your live site updates automatically within about a minute

**Even easier:** paste your article text to Claude in chat and ask it to add the article to Dateline RH — Claude will write the correct `articles.js` code for you to upload.

## Publishing this site for free

This site is hosted using **GitHub Pages**, which is free and requires no server:

1. Go to **Settings → Pages** in this repository
2. Under "Source," select **Deploy from a branch** → branch: `main`, folder: `/ (root)`
3. Save, and wait about a minute
4. Your site will be live at `https://<your-username>.github.io/dateline-rh/`

## Files in this repository

- `index.html` — the website itself (design, layout, logic)
- `articles.js` — your articles. This is the only file you'll usually need to edit
- `README.md` — this file

---

*Built for Raza Hamdani, Islamabad.*
