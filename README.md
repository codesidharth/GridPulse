# GridPulse – Renewable Energy Grid Performance Monitor

A static, responsive dashboard (Shopify Polaris-inspired design) with seven modules:
Grid Overview (with 3D grid topology), Power Generation Statistics, Grid Load Monitoring,
Energy Distribution, Supply–Demand Comparison, Grid Alerts and Performance Reports.

No build step. Everything is in `index.html`. It loads three.js, Chart.js and the Inter font
from CDNs, so the device needs an internet connection.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit http://localhost:8000.

## Deploy with GitHub Pages
1. Create a GitHub repo and push these files to the `main` branch.
2. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. Push again (or run the workflow from the **Actions** tab). Your live URL will be
   `https://<your-username>.github.io/<repo-name>/`.

## Other hosts
- **Netlify:** drag the folder onto https://app.netlify.com/drop, or import the repo (no build command, publish directory `.`).
- **Vercel:** import the repo, framework preset **Other**, no build command.

## Using real data
All numbers are simulated. The data arrays are at the top of the `<script>` block in `index.html`
(`solar`, `wind`, `hydro`, `dem`, `ALERTS`, `REP`, region and substation lists). Replace them with
values from your API and re-render.
