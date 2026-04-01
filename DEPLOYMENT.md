# Firebase Hosting setup for `zantypodow.com`

This repo is now scaffolded for deployment to `Firebase Hosting` from `GitHub Actions`.

## What is in the repo

- `firebase.json`: Hosting config, serving the built site from `dist/`
- `.firebaserc`: Firebase project binding placeholder
- `.github/workflows/deploy.yml`: CI workflow that builds `dist/` and deploys it
- `.gitignore`: ignores generated Firebase and build output

## 1. Create the Google project and Hosting site

1. Create or choose a Google Cloud project.
2. Add Firebase to that project.
3. Enable `Firebase Hosting`.
4. Replace `REPLACE_WITH_FIREBASE_PROJECT_ID` in `.firebaserc` with the Firebase project ID.

## 2. Create a deploy service account

Create a dedicated service account for GitHub deploys and grant the minimum needed roles for Hosting deploys.

Recommended starting roles:

- `Firebase Hosting Admin`
- `Service Account Token Creator` only if you later move to Workload Identity Federation

For the current workflow, download a JSON key for that service account.

## 3. Add GitHub repository secrets

In the GitHub repository, add:

- `GCP_PROJECT_ID`: your Firebase / Google Cloud project ID
- `GCP_SA_KEY`: the full JSON contents of the service account key

## 4. Connect the custom domain

In `Firebase Hosting`:

1. Add `zantypodow.com` as a custom domain.
2. Add `www.zantypodow.com` as a second custom domain.
3. Follow Firebase's DNS verification instructions exactly.

Expected end state:

- `zantypodow.com` serves the site
- `www.zantypodow.com` redirects to `zantypodow.com`
- Google-managed TLS is issued for both hostnames

Your DNS provider will need the exact records Firebase gives you at setup time. Those records vary, so do not guess them.

## 5. First deploy

After the repo is pushed to GitHub:

1. Push to `main` or `master`
2. GitHub Actions runs `.github/workflows/deploy.yml`
3. The workflow copies the static files into `dist/`
4. Firebase Hosting publishes the contents of `dist/`

## Local deploy option

If you want to test a manual deploy locally:

```bash
mkdir -p dist
cp index.html dist/
cp Darwin_Perth.docx dist/
cp -R extracted_docx dist/
firebase deploy --only hosting
```

## Future Hugo migration

The repo is set up so the deploy target is always `dist/`.

When you add Hugo later, keep the homepage and blog on the same Firebase Hosting site by building Hugo output into `dist/` instead of copying the current static files manually.

Two clean options later:

- Replace the current copy step with a Hugo build that writes into `dist/`
- Build the blog into `dist/blog/` if you want the blog under `zantypodow.com/blog/`

No domain or certificate rework should be needed for that change.
