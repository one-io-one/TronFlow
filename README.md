# TronFlow

TronFlow is a responsive, GitHub Pages-ready **earning-platform interface prototype**. It demonstrates a professional rewards dashboard with sample daily check-ins, daily tasks, a timed hourly activity, referral UI, activity history, a mock withdrawal-request flow, and terms/safety information.

## Run locally

Open `index.html` in a modern browser or serve the repository root with a static web server. No build step, external JavaScript dependency, wallet library, or backend is required.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then save.
4. Wait for the deployment. GitHub displays the published URL in Pages settings.

The site entry point is `index.html`.

## Prototype features

- Responsive dashboard with overview cards, task and activity navigation, referral preview, withdrawal preview, and terms.
- Daily check-in with a consecutive-day streak calculated by UTC calendar day.
- Sample daily task claims and an hourly activity with a one-hour cooldown.
- Browser-local activity history and progress, plus a reset control.
- Copyable sample referral link, with no referral attribution or tracking.
- Mock withdrawal request form and local request history.
- Accessible buttons, responsive mobile navigation, and reduced-motion support.

## Critical limitations

This is **not a live earning or payment service**. Every displayed credit is fictional demo data with no cash or token value. Tasks are not independently verified. Referral signups are not tracked. A mock withdrawal request does not submit to an operator and does not send funds. No wallet is connected, no deposit is accepted, and no blockchain transaction occurs. Do not provide a real wallet address, credentials, private keys, recovery phrases, or other sensitive information.

The site stores demo state in browser `localStorage` only. It is not associated with a user account, is not synchronized to a server, and can be removed by clearing browser data or using **Reset demo data**. This implementation deliberately makes no claim that any real reward, earning, or payout function is operational.

## What production would still require

A real, multi-user rewards service cannot be completed as a static HTML site. Before offering real-value rewards or payouts, the project would need, at minimum:

- A secure backend, authentication, authorization, and server-side session management.
- A server-authoritative ledger with idempotent reward processing and audit logs.
- Server-verified task completion, daily/hourly eligibility rules, UTC/time-zone policy, and anti-bot/anti-abuse controls.
- Secure referral attribution, consent, fraud checks, and transparent eligibility terms.
- A properly operated payout provider or audited blockchain integration, treasury controls, transaction reconciliation, and customer support.
- Privacy disclosures, data retention and deletion workflows, incident response, and jurisdiction-specific legal/compliance review.
- Tests, monitoring, backups, rate limits, secure secret management, and an operator responsible for resolving disputes.

Do not enable real payouts by only changing the front-end labels. Any live reward program needs the services and independent review above. This prototype is not affiliated with or endorsed by Telegram or the TRON network.
