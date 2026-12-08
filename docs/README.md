# Happy Career public pages

This folder contains the static public pages for Happy Career. Publish the contents of `docs/` with GitHub Pages to host the landing page, privacy policy, and account-deletion request instructions.

## Pages

- `index.html` — public landing page
- `privacy-policy.html` — privacy policy
- `account-deletion.html` — instructions for requesting account deletion

## GitHub Pages deployment

GitHub Pages is currently publishing the repository root from the `arena/742f5f26-happy-career-policy` branch. These files live in `docs/`, so their public paths include `/docs/`:

- Home: `https://aghori69.github.io/happy_career_policy/docs/`
- Privacy policy: `https://aghori69.github.io/happy_career_policy/docs/privacy-policy.html`
- Account deletion: `https://aghori69.github.io/happy_career_policy/docs/account-deletion.html`

The privacy policy and account-deletion pages are intended for public access without login. If you change the Pages source to the `/docs` folder, remove `/docs` from those URLs. Confirm the deployed pages and links before entering their URLs in Google Play Console.

## Before relying on these pages

- Keep the contact address in the legal pages current and monitored: `pandeyenterprises420@gmail.com`.
- The account-deletion page directs users to email; it does not automatically delete accounts. Respond to requests, verify account ownership, and complete or explain deletion/retention as applicable.
- Verify every statement in the privacy policy against the app's actual data collection, Firebase configuration, and retention practices before treating it as a legal compliance document.
- This repository contains only the public pages, not the Flutter app, Firebase rules, or a backend deletion implementation.
