# Word2GOD: One God, One Message

An interactive timeline of the prophets of the Quran.

An interactive, visual timeline of the 25 prophets named in the Quran, from Adam to Muhammad ﷺ, all calling to worship the One God.

**Live site:** https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/

## Features
- Swipe through the prophets, with picture cards instead of long text
- Tap any card to zoom into the story, with a "Read more" option
- Zoomable timeline view (🔍): zoom in for more detail
- Quran references for every prophet

## Publish on GitHub Pages
1. Create a new public repository on GitHub.
2. Upload ALL files in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md` (Add file → Upload files).
3. Go to Settings → Pages → Build and deployment.
4. Under Source choose "Deploy from a branch", then branch `main` and folder `/ (root)`, and Save.
5. After a minute your site is live at the link above.

## A note on content
Stories are based on the Quran, with verse references shown. Details from hadith or tradition are marked as such. Please have a qualified scholar review before wide sharing, and report any correction by opening an issue.

No tracking, no external libraries: it is a single HTML file.

## Turn on Donate and Feedback
Open `index.html`, find the line `const CFG={donate:'',email:'',endpoint:''};` and fill in:
- `donate`: your donation page link (the button appears only when this is set)
- `email`: an email address (the feedback form opens the visitor's email app, addressed to you)
- `endpoint`: optional. A Formspree or similar form URL, so feedback is sent directly without an email app

Leave a value empty to keep that feature hidden.

## Install on Home Screen
The ⋯ button (top left) offers Add to Home Screen, WhatsApp / Telegram / X / Facebook sharing and Copy link. The extra files above make it installable like an app and usable offline.
