# Family Trivia Spinner

A single-page family trivia game: spin the wheel, get a question from one of six categories, reveal the answer, and optionally offer a steal. 180 questions, no build step, no dependencies.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy to GitHub Pages

1. Create a new repository on GitHub and push this folder:

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. The included workflow (`.github/workflows/pages.yml`) deploys on every push to `main`.

Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

*Prefer no Actions?* Set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and delete the `.github` folder.

## Notes

- Fonts (Unbounded, Outfit) load from Google Fonts; the app falls back to system fonts offline.
