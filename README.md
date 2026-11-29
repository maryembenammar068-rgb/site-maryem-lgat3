# B2 Kompass on GitHub Pages

This folder is the public version of B2 Kompass: one page (`index.html`) that works on its own, with no server and no account.

## Put it online

1. On github.com, create a new **public** repository, for example `b2-kompass`.
2. In the repository, click **Add file → Upload files** and drop `index.html` (and `.nojekyll` if your computer shows it). Click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to **Deploy from a branch**, choose the branch **main** and the folder **/ (root)**, then click **Save**.
4. Wait one or two minutes. The site appears at `https://YOUR-USERNAME.github.io/b2-kompass/`.

To update the site later, upload the new `index.html` in the same way: it replaces the old one.

## What the public version contains

- All the exercises of the site, with their corrections, hints, translations, timers and mock exams.
- It is linked to your Supabase database: when the page opens, it reads the exercises marked **public** there, with the public "publishable" key only (it can read, never write). New public exercises appear without uploading a new file. If Supabase cannot be reached, the page uses the exercises built into it.
- Accounts (optional): sign up, log in, forgotten password, "Mon compte". A signed-in learner's progress is also saved in Supabase, so it follows them to other devices, and they can report a problem in any exercise. Passwords are handled by Supabase Auth (stored only as a hash, never in this page). Without an account, progress stays only in the visitor's browser. There is no cookie and no tracker.
- Adding exercises, for the administrator account only: "Ajouter un exercice" in the menu, or "+ Ajouter un exercice" at the top of each part. It is the same editor as in the Claude version (same forms and completeness checks). Exercises added this way are saved in Supabase and shown to everyone at once; they can be edited, duplicated, hidden or deleted from the site.
- Moderation, for the administrator account (maryembenammar068@gmail.com) only: reported problems, member accounts (block, unblock, delete), exercise visibility, and a journal of every action. The database checks the administrator role on every action, not just this page.

## What stays in the Claude version only

- The owner area: editor, "Complete with Claude", German auto-correction, history.
- Editing the exercises that come from the Claude version, and having Claude write hints, explanations and translations: done in the Claude version, then sent to Supabase automatically.
- The private inventory of the source folder (Drive links): it is deliberately left out of this public page.
