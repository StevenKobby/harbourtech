# Harbourline website — GitHub Pages upload

## Files
- `index.html` — the whole website (HTML, CSS and JavaScript in one file)
- `assets/` — demo video, poster and project images
- `CNAME` — tells GitHub Pages the custom domain is harbourline.io

## Upload to GitHub
1. Create a new GitHub repository, e.g. `harbourline-website` (public).
2. Upload `index.html`, the `assets` folder and `CNAME` to the repository root
   (drag and drop on github.com works: "Add file" -> "Upload files").
3. In the repo: Settings -> Pages -> Source: "Deploy from a branch",
   Branch: `main`, folder `/ (root)`. Save.
4. Still in Settings -> Pages, set Custom domain to `harbourline.io` and save.
   Tick "Enforce HTTPS" once it becomes available.

## Point harbourline.io at GitHub Pages (DNS at Spaceship)
Add these records for the root domain (delete any conflicting A records):
- A  @  185.199.108.153
- A  @  185.199.109.153
- A  @  185.199.110.153
- A  @  185.199.111.153
- CNAME  www  <your-github-username>.github.io

Do NOT delete MX / TXT (SPF, DKIM, DMARC) records — those are for email
(steve@harbourline.io) and must stay.

DNS can take from a few minutes to a few hours to propagate.

## Lead form
"Book a demo" opens a form that emails leads to steve@harbourline.io via
FormSubmit. The FIRST submission sends a one-time activation email to
steve@harbourline.io — click the confirm link in it, then leads flow.
Test the form yourself once after publishing.

## WhatsApp
The "Chat with us" button links to https://wa.me/971585194085.
To change the number, edit WHATSAPP_NUMBER near the top of the script
in index.html.
