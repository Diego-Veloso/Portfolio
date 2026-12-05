# Diego Veloso · Portfolio

**Current version: v4.** The full version history is at the top of `index.html`.

Personal portfolio site: business intelligence, data management and operations analytics projects.

**Live site:** https://YOUR-USERNAME.github.io

---

## 1. Before you publish (5 minutes)

Your email (diegoveloso89@gmail.com) and LinkedIn (linkedin.com/in/diegoveloso) are already filled in. Open `index.html` and search for `TODO`:

| What | Where |
|---|---|
| `YOUR-USERNAME.github.io` | contact section: replace with your real site address (this line only appears in the PDF) |
| Each project's **Result** | add a number wherever you have one (hours saved, % cost reduction, number of users) |
| WealthMe **Result** | confirm the "paid product" wording; add customer numbers if you want to share them |
| WealthMe store link (optional) | an HTML comment shows where to add a "Get WealthMe" button linking to your checkout page |


## 2. Publish on GitHub Pages (10 minutes, free)

1. Sign in to GitHub and create a **new repository** named exactly **`YOUR-USERNAME.github.io`** (replace with your GitHub username). Make it **Public**.
2. On the new repository page, click **"uploading an existing file"**.
3. Drag in `index.html`, `README.md` and the whole `assets` folder, then click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/(root)**, then click **Save**.
5. Wait 1–2 minutes and open `https://YOUR-USERNAME.github.io`. That's your link.

**Optional: custom domain.** Buy a domain such as `diegoveloso.com` (around $15/year from Namecheap, Cloudflare or Google Domains' successor, Squarespace). Enter it in **Settings → Pages → Custom domain** and follow GitHub's DNS instructions. Then tick **Enforce HTTPS**.

## 3. Make the PDF version

The site has a built-in print layout, so the PDF always matches the site.

1. Open your live site (or `index.html`) in **Chrome**.
2. Press **Ctrl+P** (Cmd+P on Mac).
3. Set **Destination: Save as PDF**, **Paper: Letter**, **Margins: Default**, and tick **Background graphics**.
4. Save as `Diego-Veloso-Portfolio.pdf`.

Redo this every time you change the site.

## 4. Where to put the link

- **LinkedIn:** Profile → *Add section* → *Featured* → *Add a link*. Also add it to the *Contact info* website field.
- **Email signature**
- **Proposals and client conversations:** link straight to the most relevant project. Every project has its own anchor:
  - `/#sbs-bi`: Geospatial BI tools (Power BI)
  - `/#sbs-data`: All-In-One KPI report
  - `/#wealthme`: WealthMe app and commercial
  - `/#moore`: Moore Flooring warehouse dashboard
  - `/#ccf`: Coca-Cola FEMSA freight management
  - `/#ampm`: AMPM / Ipiranga warehouse tool
  - `/#gazeta`: Gazeta do Povo delivery tracking (award)

  Example: *"Here's a KPI framework I built for a national facility-services company: YOUR-USERNAME.github.io/#sbs-data"*

## Versioning

Each release is numbered (v1, v2, v3…). The current number appears in four places in `index.html`: the history comment at the top, `data-version` on the `<html>` tag, the `version` meta tag, and the footer. When you change anything, update all four and add a line to the history.

## About the video

`assets/wealthme-commercial.mp4` (8.5 MB) is the WealthMe commercial. It's under GitHub's 25 MB limit for browser uploads. On the site it plays muted when visitors scroll to it, and the "Play with sound" button turns the audio on. The PDF version can't play video, so the commercial doesn't appear there.

## 5. Confidentiality check before publishing

Client names (including Walmart), employee names, store locations and revenue figures have already been blurred, and the WealthMe screenshots use the app's built-in sample data. Before you publish, take one last look at each image in `assets/` and blur anything else you wouldn't want a former employer to see online.

## Next steps that would strengthen it

- Publish one Power BI or Tableau dashboard built on a **public dataset** (Power BI *Publish to web* or Tableau Public), and add it as an interactive project.
- Add a repository with a sample Excel/VBA tool or Power BI file and a short README explaining how it works.
