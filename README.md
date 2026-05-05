# NC Math 3 EOC · Practice Hall

A self-contained web app with **275 exam-level practice problems** for the North Carolina Math 3 End-of-Course exam. 

## What's in this folder

- **`index.html`** — the entire app in one file (~237 KB). No build step, no dependencies beyond the CDN-loaded KaTeX and Google Fonts that the file pulls automatically.
- **`vercel.json`** — config for Vercel deployment (clean URLs, security headers).
- **`netlify.toml`** — equivalent config for Netlify.
- **`README.md`** — this file.

## Deploying to a public URL

Pick whichever platform you prefer. All three options below are **free** for educational use and will give you a public link you can share with students.

### Option A — Vercel (recommended; fastest)

1. Go to [vercel.com](https://vercel.com) and sign up with GitHub or email (free).
2. Click **"Add New → Project"**.
3. Choose **"Import a third-party Git repository"** OR drag-and-drop this folder using **"Upload"** if available.
   - Easiest: click **"Browse all templates"** → at the bottom there's a **"Other"** option that lets you upload a static folder directly.
4. After upload, Vercel detects it's a static site automatically. Click **"Deploy"**.
5. Within ~30 seconds, you'll get a URL like `practice-hall-abc123.vercel.app`. Copy and share.

You can later add a **custom domain** (e.g., `practice.drkelebek.com`) for free in the Vercel dashboard.

### Option B — Netlify (also recommended; very simple drag-drop)

1. Go to [app.netlify.com](https://app.netlify.com) and sign up.
2. Click **"Add new site → Deploy manually"**.
3. **Drag and drop this folder** onto the upload zone. That's it.
4. Netlify gives you a URL like `practice-hall-abc.netlify.app` immediately.

To update later, drag the updated folder onto the same site in your Netlify dashboard.

### Option C — GitHub Pages (free, requires GitHub account)

1. Create a new repository on GitHub (e.g., `nc-math3-practice-hall`).
2. Upload `index.html` to the repo (drag-and-drop in the GitHub web UI works).
3. Go to **Settings → Pages**.
4. Under "Source", select **"Deploy from a branch"** and choose `main` / root.
5. After a minute, your site is at `https://YOUR-USERNAME.github.io/nc-math3-practice-hall/`.

## Custom domain (optional)

All three platforms support free custom domains. If you have a domain (e.g., from Namecheap, GoDaddy):

- **Vercel:** Project → Settings → Domains → Add your domain. They walk you through DNS records.
- **Netlify:** Site settings → Domain management → Add custom domain. Same.
- **GitHub Pages:** Settings → Pages → Custom domain field. Add a `CNAME` file with your domain.

## Updating the app

Since the entire app is one HTML file, updating means replacing `index.html`:

- **Vercel/Netlify:** Re-upload the folder, or push to the connected Git repo if you set one up.
- **GitHub Pages:** Replace `index.html` in the repo (drag-and-drop on github.com).

The CDN cache on Vercel/Netlify clears within a minute or two; students may need to hard-refresh (Cmd+Shift+R or Ctrl+Shift+R) to see updates immediately.

## What works out-of-the-box

- ✓ All 275 questions with worked solutions
- ✓ KaTeX math rendering (loaded from CDN)
- ✓ All 33 inline SVG diagrams
- ✓ Mock exam mode (26 questions, one per topic)
- ✓ Random practice and topic browsing
- ✓ Mobile-responsive (works on phones and tablets)
- ✓ No login required, no tracking, no ads

## What's NOT persisted

Because everything is client-side and uses in-memory state only, the following are **NOT saved between sessions**:

- Student progress / topic accuracy
- Mock exam scores
- Which questions a student has attempted

Each student session is independent. If you want persistent per-student progress, that requires either:
- localStorage (simplest — would need a small JS change)
- A backend with student accounts (much larger build)

If either of these would be valuable, let me know and I can add them.

## License & attribution

This app and its content are © 2025–2026. All practice problems are original works targeting publicly published North Carolina Math 3 standards. A subset are inspired by the format of NCDPI's *publicly released* 2018 NC Math 3 EOC Form (freely available on the NCDPI website) and are labeled accordingly.

**This app is not affiliated with, endorsed by, or sponsored by the North Carolina Department of Public Instruction.** References to NC.M3 standards (e.g., NC.M3.A-APR.2) are descriptive citations of the public curriculum requirements those standards represent.

KaTeX (math rendering): MIT License.
Crimson Pro and Inter fonts: SIL Open Font License.

## Support

If something looks broken, open the browser console (F12) and check for errors. Most likely culprits:

- CDN block (school firewall blocking `cdnjs.cloudflare.com` or `fonts.googleapis.com`) — talk to IT
- Old browser (the app needs a reasonably modern browser; Chrome/Edge/Safari from 2020 onward should be fine)
- Cached old version — hard-refresh with Cmd+Shift+R / Ctrl+Shift+R
