# SIMKeeper website

Independent, build-free HTML/CSS support website. No iOS source, JavaScript, dependencies, analytics, cookies, or external font/image requests.

- `index.html`: support landing page
- `privacy.html`: English privacy policy (default)
- `privacy.zh-Hans.html`: Simplified Chinese privacy policy
- `privacy.zh-Hant.html`: Traditional Chinese privacy policy
- `styles.css`: shared responsive dark styling
- `.nojekyll`: serve plain static files

The SIMK header is text, not a replacement logo image. Language selection uses ordinary links and works without JavaScript. GitHub hosting may process technical request information as described in the policy.

## Local preview

Run `python3 -m http.server 8080` from this directory, then visit `http://localhost:8080`.

## Publish (not yet deployed)

1. While signed in as jerrynamt, check that no public or private `simkeeper` repository exists. If it does, STOP; do not upload or overwrite.
2. Create a new **public** repository named `simkeeper`. Upload only this directory's website files into its default branch root. Do not upload iOS source, tokens, or local verification evidence.
3. In Settings → Pages, select **Deploy from a branch**, the default branch (normally `main`), and **/(root)**; Save.
4. Wait for the Pages deployment to succeed, then verify both URLs below. Do not claim deployment before both return successfully.

Intended URLs:
- https://jerrynamt.github.io/simkeeper/
- https://jerrynamt.github.io/simkeeper/privacy.html

[Official GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Contact: jerrynamt@gmail.com
