# AI Streaming Studio — GitHub Pages site

Static product overview, reviewer guide, documentation and privacy page for the AI Streaming Studio Go Live profile.

## Publish

1. Create a **public** GitHub repository, e.g. `aistreamingstudio-site` (do not use a `username.github.io` repository unless you want the site at the root).
2. Upload the **contents of this folder** to the repository root:
   - `index.html`
   - `reviewer.html`
   - `docs.html`
   - `privacy.html`
   - `styles.css`
   - `.nojekyll`
   - `assets/product-management.png`
   - `assets/voice-studio.png`
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Branch `main`, folder `/ (root)`, then **Save**.
5. Wait for the deployment. The Pages URL will be:
   `https://<your-github-username>.github.io/aistreamingstudio-site/`
6. Open that URL in a private/incognito window (not signed in) to verify it is public.

Alternative with Git:

```sh
git init
git branch -M main
git remote add origin https://github.com/<your-username>/aistreamingstudio-site.git
git add .
git commit -m "Add AI Streaming Studio product overview"
git push -u origin main
```

Then enable Pages as above.

## Important

- Do not put source code, `.env`, API keys, OAuth tokens, real database files or the installer in this public repository.
- Use the Pages URL in Shopee Go Live → **Product URL**.
- The Pages URL does **not** replace the OAuth callback / Redirect URL domain. Those are separate values.
- Pages is static only; it does not run the AIStreamingStudio backend.
