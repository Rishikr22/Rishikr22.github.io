# Rishi Kumar — Portfolio

Live site: https://rishikr22.github.io/

## Project structure

```text
index.html                 # GitHub Pages entry point
frontend/
  css/style.css            # Responsive styles
  js/main.js               # Production React bundle
  legacy/script.js         # Previous script (not loaded by index.html)
backend/
  README.md                # No backend is required for this static site
assets/
  certificates/            # Certificate images
  fonts/                   # Local font files and licenses
  images/                  # Profile and portrait images
  projects/                # Power BI DAX examples
  Rishi_Kumar_Resume.pdf    # Resume (stable public URL)
```

## Run locally

From the repository root, run `python -m http.server 8000` and open http://localhost:8000/. No build step or dependencies are necessary for the current checked-in bundle. GitHub Pages serves `index.html` from the root.

The bundled React file contains the current application and vendor code. The older `frontend/legacy/script.js` is retained for reference but is not used on the live site. The contact section opens an email client; it does not send through a backend.
