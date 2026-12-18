# EUDR Knowledge & Readiness Suite — Splash Page

A fast, zero-dependency, trilingual (**EN / FR / ES**) portal page connecting the three EUDR platforms:

1. **Congo Basin EUDR Timber Export Navigator** (Private Sector · EN / FR)
   `https://andreseconomist.github.io/congo-basin-eudr-navigator/`
2. **From Plot to Port** (Governments & Policy · EN / FR / ES)
   `https://andreseconomist.github.io/eudr-gov-policy/`
3. **EUDR Congo Basin SME — Training & Readiness Lab** (E-Learning · EN / FR / ES)
   `https://andreseconomist.github.io/eudr-training/`

## Structure

```text
.
├── index.html               # Semantic HTML5, metadata, and accessible modals
├── styles.css               # Shared design system, responsive grid, print styles
├── app.js                   # EN / FR / ES i18n dictionary, persistence, modal handlers
├── assets/
│   ├── card-navigator.png   # Editorial illustration for the Private Sector Navigator
│   ├── card-policy.png      # Editorial illustration for From Plot to Port
│   └── card-training.png    # Editorial illustration for the E-Learning Platform
└── README.md
```

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` (append `?lang=en`, `?lang=fr`, or `?lang=es` to preview a specific language).

## Deploy to GitHub Pages

1. Push this directory to a GitHub repository (e.g., `eudr-portal` or `eudr-hub`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. Your portal will be live at `https://andreseconomist.github.io/<repo-name>/`.

## Funding & Attribution

Prepared by a team from the World Bank Group · Financed by the Umbrella Facility for Trade Trust Fund.
