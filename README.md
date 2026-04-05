# School Learning Apps

Static HTML apps built by teachers using Gemini Canvas, deployed via Vercel.

## How to add a new app

1. Create a new folder inside `apps/` (use lowercase, hyphens, no spaces): e.g. `apps/times-tables-quiz/`
2. Put the HTML file inside as `index.html`
3. Make sure it includes `<meta name="viewport" content="width=device-width, initial-scale=1">`
4. Add an entry to the app list in the root `index.html`
5. Commit and push — Vercel deploys automatically

## Folder structure

```
school-apps/
├── apps/
│   ├── _template/index.html       ← copy this to start a new app
│   ├── example-vocab-match/       ← demo app
│   └── (new apps go here)
├── docs/teacher-guide.md          ← step-by-step for teachers
├── index.html                     ← landing page for parents
├── vercel.json                    ← routing config
└── README.md                      ← this file
```

## URL pattern

Each app is available at: `https://sbs-apps.vercel.app/apps/[folder-name]/`

## Notes

- No build step, no npm, no framework — just static HTML files
- If Gemini Canvas outputs React/JSX, convert to plain HTML before adding
- Keep each app self-contained in one `index.html` (inline CSS + JS)
