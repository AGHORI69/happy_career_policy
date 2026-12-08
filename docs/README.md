# Happy Career public pages

This folder contains the static public pages for Happy Career. Publish the contents of `docs/` with GitHub Pages to host the landing page, privacy policy, and account-deletion request instructions.

## Pages

- `index.html` — public landing page
- `privacy-policy.html` — privacy policy
- `account-deletion.html` — instructions for requesting account deletion

## GitHub Pages deployment

The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. It deploys these static pages when changes are pushed to `main` or manually dispatched. In the repository settings, ensure **Pages → Build and deployment → Source** is set to **GitHub Actions**. The public site URL is `https://aghori69.github.io/happy_career_policy/` once the workflow succeeds.

The privacy policy and account-deletion pages are intended for public access without login. Confirm the deployed pages and links before entering their URLs in Google Play Console.

## Before relying on these pages

- Keep the contact address in the legal pages current and monitored: `pandeyenterprises420@gmail.com`.
- The account-deletion page directs users to email; it does not automatically delete accounts. Respond to requests, verify account ownership, and complete or explain deletion/retention as applicable.
- Verify every statement in the privacy policy against the app's actual data collection, Firebase configuration, and retention practices before treating it as a legal compliance document.
- This repository contains only the public pages, not the Flutter app, Firebase rules, or a backend deletion implementation.
