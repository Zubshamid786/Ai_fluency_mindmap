# AI Fluency — Interactive Mind Map

An interactive, collapsible mind map summarising Anthropic's *AI Fluency: Framework & Foundations* course. Click any node to expand it; the right-hand panel shows the notes for that concept. The four core competencies (the **4Ds** — Delegation, Description, Discernment, Diligence) are numbered for sequential recall.

## Live demo

Once published with GitHub Pages, your map will be available at:

```
https://<your-username>.github.io/<repo-name>/
```

## Run locally

Just open `index.html` in a browser — no build step, no dependencies. D3 v7 is loaded from a CDN.

## Publish to GitHub Pages — fastest path (no git CLI needed)

1. Go to <https://github.com/new> and create a new **public** repository, e.g. `ai-fluency-mindmap`. Skip the "Add a README" option (this folder already has one).
2. On the empty repo page, click **uploading an existing file**.
3. Drag both `index.html` and `README.md` from this folder into the upload area, then click **Commit changes**.
4. Open **Settings → Pages**.
5. Under *Build and deployment*, set **Source** = `Deploy from a branch`, **Branch** = `main`, folder = `/ (root)`. Click **Save**.
6. Wait ~30–60 seconds, then refresh the Pages tab. Your live URL appears at the top.

## Publish via git CLI (if you prefer)

```bash
cd ai-fluency-mindmap
git init
git add .
git commit -m "Initial commit: AI Fluency mind map"
git branch -M main
git remote add origin https://github.com/<your-username>/ai-fluency-mindmap.git
git push -u origin main
```

Then enable Pages in **Settings → Pages** as in step 4–6 above.

## Credits

Course content by Rick Dakan, Joseph Feller, and Anthropic — *AI Fluency: Framework & Foundations*, released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). This mind map is a structural summary intended for personal study and concept recall.
