# TronFlow

TronFlow is a static, GitHub Pages-ready Telegram game discovery directory. It includes searchable game cards, genre filters, sorting, browser-local favorites, game details, and a submission form.

## Run locally

Open `index.html` in a modern browser, or serve this directory with any static web server. No build step or dependencies are required.

## Publish with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`, then save.
4. Wait for the Pages deployment to finish. The site URL is shown in the Pages settings.

`index.html` is the Pages entry point. The older `gemini-code-1796248065664.html` file is retained as-is.

## Telegram game listing template

Use this template when preparing a directory entry:

```text
Name: [Game or mini app name]
Category: [Arcade | Puzzle | Strategy | Casual | Social]
Telegram URL: https://t.me/[bot_or_mini_app]
Description: [One or two factual sentences describing the experience]
Tags: [up to five comma-separated tags]
Icon: [one emoji]
```

Only submit links you have checked. Avoid claims about rewards, payouts, or wallet safety unless you can independently verify them.

## Demo and storage notes

- The six starter cards are illustrative examples, not verified or endorsed Telegram games. They intentionally have no launch links.
- New submissions and favorites are stored in the visitor's browser using `localStorage`; they are not sent to a server, shared with other visitors, or moderated centrally.
- The submission form accepts HTTPS links on `t.me` or `telegram.me`. A production public directory needs a backend, review/moderation, and abuse protections.
- Do not enter credentials, wallet seed phrases, or other secrets into this site.
