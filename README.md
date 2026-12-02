# TronFlow

TronFlow is a GitHub Pages-ready, static Telegram mini app discovery directory. The current implementation is a polished front-end prototype with search, category filters, sorting, favorites, listing details, a submission form, a reusable listing template, product overview, and an FAQ.

## Run locally

Open `index.html` in a modern browser or serve this folder with a static web server. There is no build step or external JavaScript dependency.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then save.
4. Wait for the deployment. GitHub displays the published URL in the Pages settings.

The site entry point is `index.html`.

## Included features

- Responsive corporate-style directory landing page with an overview, features, and FAQ.
- Search across app names, descriptions, categories, and tags.
- Category filters, featured/name/recent sorting, and browser-local favorites.
- Listing detail dialog, link validation, submission form, and copyable listing template.
- Accessible labels, keyboard dismissal for the dialog, and reduced-motion support.

## Important prototype limitations

- The built-in cards are explicitly labeled illustrative concepts. They are not claims about live apps and have no launch URLs.
- User submissions and favorites are stored in the visitor's browser with `localStorage`; they are not public, shared, moderated, or backed up. Clearing browser data removes them.
- A production multi-user directory requires a backend or content repository, moderation/review, abuse protection, and an operator privacy policy. This static site does not implement those services.
- TronFlow does not provide, verify, or guarantee rewards, earnings, wallet connections, or payouts. Do not enter credentials, wallet seed phrases, private keys, or other secrets.
- Telegram is a third-party service. This independent directory is not affiliated with or endorsed by Telegram.

## Listing template

```text
Name: [App or game name]
Category: [Arcade | Puzzle | Strategy | Casual | Social]
Telegram URL: https://t.me/[public_bot_or_app]
Description: [One or two factual sentences]
Tags: [up to five comma-separated tags]
Icon: [one emoji]
```
