# Midnight Yatai on GitHub Pages

[Play Midnight Yatai](https://midnight-yatai.nihongogrove.top/) · [How to play](https://midnight-yatai.nihongogrove.top/about.html) · [Game source and controls](https://github.com/WesleySabino/japanese-games/tree/main/03-midnight-yatai) · [Asset credits](https://github.com/WesleySabino/japanese-games/blob/main/THIRD_PARTY_NOTICES.md)

This repository publishes Midnight Yatai independently of Kana Rain and Kotoba Bloom. The game and all contributions live in [Japanese Games](https://github.com/WesleySabino/japanese-games).

## Publish a new version

1. Merge the game changes into `WesleySabino/japanese-games` on `main`.
2. Open [Publish Midnight Yatai](https://github.com/WesleySabino/midnight-yatai-pages/actions/workflows/pages.yml) and choose **Run workflow** on `main`.
3. Check the tested source revision in the run summary and the deployment result. Visit the game in a fresh tab, serve the first order and verify offline reload.

The workflow runs unit tests, builds the game and checks the web and standalone editions in Chromium. Only `03-midnight-yatai/dist/` goes to Pages. Changes to the deployment workflow also trigger a release. Commits to the game repository alone do not deploy the game.

## Hosting

Use GitHub Actions as the Pages source and set the custom domain to `midnight-yatai.nihongogrove.top`. In Spaceship, the `midnight-yatai` CNAME points to `wesleysabino.github.io` with a 30-minute TTL. Keep HTTPS enforced after GitHub issues the certificate.
