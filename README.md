# SIMKeeper website

Independent, build-free HTML/CSS support website. No iOS source, JavaScript, dependencies, analytics, cookies, or external font/image requests. The SIMK header is plain text.

## Pages

- index.html: support landing page
- privacy.html: English privacy policy (default)
- privacy.zh-Hans.html: Simplified Chinese
- privacy.zh-Hant.html: Traditional Chinese
- styles.css: responsive dark styling
- .nojekyll: static publishing

Language selection uses ordinary links. GitHub hosting may process technical request information as described in the policy.

## Publishing

GitHub Pages publishes this independent public repository from main, /(root), using Deploy from a branch. Only website files belong here; never upload iOS source, credentials, or verification artifacts.

- Support: https://jerrynamt.github.io/simkeeper/
- Privacy: https://jerrynamt.github.io/simkeeper/privacy.html

Both URLs returned HTTP 200 on December 4, 2026 (Asia/Shanghai). After updates, wait for Pages deployment before checking the live URLs.

## Local preview

Run `python3 -m http.server 8080` from this directory and open http://localhost:8080.

Contact: jerrynamt@gmail.com
