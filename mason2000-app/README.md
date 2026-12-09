# Mason 2000 GRE Vocab

A small phone-friendly web app for learning the Mason 2000 GRE word list with spaced repetition.

## Personalize
Open `index.html` and edit the `CONFIG` block near the top of the script: her name, your name, and the milestone notes.

## Try it locally
Double-click `index.html`. Everything works offline except the install-to-home-screen feature, which needs a hosted https URL.

## Deploy (private repo, public site)
1. Create a **private** repo on GitHub and upload these files (Add file → Upload files).
2. Go to https://app.netlify.com → Add new site → Import from Git → pick the repo. Leave the build command empty and set the publish directory to `/`. Deploy.
   (Cloudflare Pages works the same way.) Both are free and work with private repos.
3. Every time you push a change to GitHub, the site updates automatically.

Alternatively, GitHub Pages can serve from a private repo **only on a paid plan (GitHub Pro)**: Settings → Pages → Deploy from branch → `main` / root.

## On her phone
Open the URL in Safari (iPhone) or Chrome (Android) → Share → **Add to Home Screen**. It then opens full-screen with its own icon and works offline.

## Data
- Progress is saved on her device (browser storage). Settings → Back up lets her move it to another device.
- Each word has a short GRE-focused definition and a Chinese (Traditional) gloss; extra dictionary senses come from WordNet (Princeton).
