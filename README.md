# OPO-Commission-Calculator

## Run locally

This project is a single static HTML file. You can open it directly:

- Double-click `index.html` to open it in your browser, or
- Serve the folder with a simple HTTP server (prevents some browser restrictions on local files):

```bash
cd /home/aral/Desktop/yasi/OPO-Commission-Calculator
python3 -m http.server 8080
# then open http://localhost:8080/index.html
```

## Deploy to Vercel (Static Hosting)

Vercel can host this as a static site. A minimal `vercel.json` is included.

### One-time setup
```bash
npm i -g vercel   # or: pnpm add -g vercel
vercel login      # follow the prompt once
```

### Deploy
```bash
cd /home/aral/Desktop/yasi/OPO-Commission-Calculator
vercel --prod
```

Notes:
- The `vercel.json` uses static hosting and routes all paths to `index.html`.
- No build step is required.
- If you add more static assets later (images, CSS, JS), just keep them alongside `index.html` and redeploy.

## File structure

```
OPO-Commission-Calculator/
  ├─ index.html          # App (self-contained)
  ├─ vercel.json         # Vercel static config
  └─ README.md
```

## Troubleshooting
- If the page doesn’t update after deploy, try `vercel --prod --force` to purge cache.
- If double-clicking `index.html` doesn’t run scripts, use the local server method above.
