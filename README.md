# LE Robotics — Welding Robot ROI Calculator

Live deployment package for the Maverick Series ROI Calculator.
Built with React + Vite + Tailwind CSS + Recharts.

---

## Prerequisites

- Node.js 18 or higher — download at https://nodejs.org
- A free Vercel account — sign up at https://vercel.com

---

## Option A — Deploy in 5 Minutes (Drag & Drop to Vercel)

This is the fastest path. No GitHub required.

**Step 1 — Install dependencies and build**

Open a terminal in this folder and run:

```bash
npm install
npm run build
```

This creates a `dist/` folder — that's your production app.

**Step 2 — Upload to Vercel**

1. Go to https://vercel.com/new
2. Click **"Import Third-Party Git"** → choose **"Upload"** (or drag and drop)
3. Drag the entire `dist/` folder into the upload zone
4. Click **Deploy**

Vercel gives you a live URL in about 30 seconds (e.g. `le-roi-calculator.vercel.app`).

---

## Option B — Deploy via GitHub (recommended for updates)

This lets you push updates to GitHub and Vercel redeploys automatically.

**Step 1 — Create a GitHub repository**

1. Go to https://github.com/new
2. Name it `le-robotics-roi-calculator`
3. Set it to Private
4. Do NOT add README or .gitignore (already included here)

**Step 2 — Push this folder to GitHub**

In a terminal inside this folder:

```bash
git init
git add .
git commit -m "Initial deploy — LE Robotics ROI Calculator"
git remote add origin https://github.com/YOUR_USERNAME/le-robotics-roi-calculator.git
git push -u origin main
```

**Step 3 — Connect to Vercel**

1. Go to https://vercel.com/new
2. Click **"Import Git Repository"**
3. Select your repo
4. Leave all settings as default — Vercel auto-detects Vite
5. Click **Deploy**

---

## Option C — Custom Domain (calculator.lerobotics.ai)

Do this after Option A or B gives you a live Vercel URL.

**Step 1 — Add domain in Vercel**

1. Open your project in the Vercel dashboard
2. Go to **Settings → Domains**
3. Type `calculator.lerobotics.ai` and click **Add**
4. Vercel shows you a CNAME record to add

**Step 2 — Add DNS record at your registrar**

Log in to wherever lerobotics.ai DNS is managed (GoDaddy, Cloudflare, etc.) and add:

| Type  | Name       | Value                  |
|-------|------------|------------------------|
| CNAME | calculator | cname.vercel-dns.com   |

DNS propagates in 5–30 minutes. Vercel provisions SSL automatically.

Your calculator is then live at:
**https://calculator.lerobotics.ai**

---

## Running Locally (for testing before deploy)

```bash
npm install
npm run dev
```

Opens at http://localhost:5173

---

## Making Updates

Open `src/App.jsx` in any text editor to:
- Change default values (wages, production rates, robot cost)
- Update the pitch headline text
- Adjust brand colors (search for `const C = {` near the top)

After changes, redeploy with:
```bash
npm run build
```
Then re-upload `dist/` to Vercel, or if using GitHub just `git push` and Vercel auto-deploys.

---

## File Structure

```
le-roi-calculator/
├── index.html          ← page title, SEO meta tags, Open Graph
├── package.json        ← dependencies
├── vite.config.js      ← build config
├── tailwind.config.js  ← CSS utility config
├── postcss.config.js   ← CSS processing
├── .gitignore
├── README.md           ← this file
└── src/
    ├── main.jsx        ← React entry point
    ├── App.jsx         ← full ROI calculator (edit this)
    └── index.css       ← Tailwind base styles
```

---

## Support

Built by LE Robotics internal tooling.
Questions: contact the development team.
