# Happy Career public site

This folder is ready to publish on **GitHub Pages** and is also the source of the Play Store privacy policy URL.

## What is here

- `index.html` — public landing page for Happy Career
- `privacy-policy.html` — privacy policy page, generated from `../PRIVACY_POLICY.md`

## Publish the privacy policy (quickest option)

1. Create a GitHub repository (public or private — Pages works on public repos for free; private repos need a paid plan).
2. Push this project, keeping `docs/` at the repository root.
3. In the repo, go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
4. Choose branch `main` and folder `/docs`, then **Save** [1](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
5. Wait up to 10 minutes, then open `https://<your-username>.github.io/<repo-name>/`.
6. Use `https://<your-username>.github.io/<repo-name>/privacy-policy.html` as the **Privacy policy URL** in Google Play Console.

## Publish the Flutter web app too

GitHub Pages only serves static files, and a Flutter **web** build is static, so it works. Use the included workflow `.github/workflows/deploy-web.yml`:

1. Copy `.github/workflows/deploy-web.yml` into your repo at the same path.
2. Replace `<repo-name>` in the `--base-href` flag with your repository name.
3. In **Settings → Pages**, set Source to **GitHub Actions**.
4. Push to `main`; the workflow builds `flutter build web --release` and deploys it [1](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

The web app will be at `https://<your-username>.github.io/<repo-name>/`.

## Security rules before making the repo public

Safe to publish (they are client-side by design):

- `lib/firebase_options.dart` — Firebase web API keys are meant to be public; access is controlled by Security Rules and App Check if enabled.
- `firestore.rules`, `storage.rules`, the Flutter source, and this `docs/` folder.

**Never publish:**

- Service-account keys or `GOOGLE_APPLICATION_CREDENTIALS` files (keep them out of the repo; `.gitignore` already excludes `service-account*.json`)
- `.env` files, FCM server keys, or any private keys
- Emulator auth tokens or real user data exports

If a secret was ever committed, rotate it immediately in the Google Cloud/Firebase console and remove it from git history.

## Limits to know

GitHub Pages limits: published site ≤ 1 GB, soft bandwidth limit 100 GB/month, soft limit 10 builds/hour, 10-minute build timeout [2](https://figment.so/blog/github-pages). A Flutter web release build is typically a few MB, so this is fine.
