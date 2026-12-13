# YouTube Shorts Uploader — static site

Two static pages for the Google OAuth verification and YouTube API Services compliance forms:

- `index.html` — homepage (app purpose, features, contact, link to the privacy policy)
- `privacy.html` — Privacy Policy (includes the Google API Services User Data Policy / Limited Use statement)

No build step, no JavaScript, no external assets. Only these files belong in the repo. **Never add `credentials/`, `token.json` or `client_secrets.json`.**

## Publish on GitHub Pages

1. Create a **public** repository on GitHub named e.g. `ngflexy-youtube-bot` (no README/licence — start empty).
2. From this `site/` folder:
   ```bash
   git init -b main
   git add index.html privacy.html README.md
   git commit -m "Add homepage and privacy policy"
   git remote add origin https://github.com/<your-username>/ngflexy-youtube-bot.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, Branch: **main**, Folder: **/ (root)**, then **Save**.
4. After ~1 minute the site is live at:
   - Homepage: `https://<your-username>.github.io/ngflexy-youtube-bot/`
   - Privacy policy: `https://<your-username>.github.io/ngflexy-youtube-bot/privacy.html`

## Use the URLs in Google's forms

- Google Cloud Console → **Google Auth Platform → Branding**: homepage + privacy policy links above.
- YouTube API Services compliance audit form: primary website URL + privacy policy URL.

**Domain note:** Google's OAuth branding verification normally requires an *authorized domain* you can prove ownership of in Google Search Console. `github.io` is a shared domain and generally cannot be verified that way. If Google rejects it, use a custom domain you own (GitHub Pages supports one: Settings → Pages → Custom domain) or a domain-level Search Console property you control.
