# Exitone website

Home, support and privacy pages for **Exitone** by GEFYRA studio. Plain HTML, no build tools needed to host.

- `index.html`: home page
- `support.html`: App Store **Support URL**
- `privacy.html`: App Store **Privacy Policy URL**

To change a text, edit `build.py` and run `python3 build.py`; it rewrites the three pages.

Hosting: same as Ready — a public GitHub repo (e.g. `exitone`) with these files at the root,
Settings › Pages › Deploy from branch › `main` / root.
Then the URLs are `https://konstantinos-prepis.github.io/exitone/support.html` and `.../privacy.html`.
