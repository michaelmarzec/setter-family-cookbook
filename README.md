# Setter Family Cookbook

The family cookbook website: every recipe from the spiral-bound original, plus new recipes and notes added by the family.

## Files
- `index.html` – the whole site
- `recipes.json` – the 539 recipes from the original book
- `firestore.rules` – who can read and write the shared recipes and notes
- `CNAME` – tells GitHub Pages to use setterfamilycookbook.com

## One-time setup

### 1. Firebase (done)
The Firebase project `setter-family-cookbook` is set up: Firestore database (US), public read/add rules from `firestore.rules`, and its web settings are already in `index.html`. Manage it at console.firebase.google.com.

### 2. GitHub Pages
1. Put these files at the top level of a GitHub repo.
2. **Settings > Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Under **Custom domain** enter `setterfamilycookbook.com` and save.

### 3. The domain (at your registrar)
Add these DNS records:
- `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `CNAME` record for `www` pointing to `<your-github-username>.github.io`

When GitHub shows the domain as verified, tick **Enforce HTTPS**.

## Fixing or removing a recipe or note
Anyone can add recipes and notes from the website, but nobody can delete from it. To fix or remove something, open Firebase console > Firestore > Data and edit or delete the document in `recipes` or `notes`.
