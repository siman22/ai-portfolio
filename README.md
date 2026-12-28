# AI portfolio

A static site with no build step: plain HTML and one stylesheet.

```
index.html               homepage with the project cards
style.css                all styling
projects/*.html          one page per case
assets/reports/*.pdf     your own reports only (no course papers, which are under copyright)
assets/figures/*.png     figures from the reports
.nojekyll                tells GitHub Pages to serve the files as they are
```

## Publish on GitHub Pages

1. On github.com, create a new **public** repository, for example `ai-portfolio`, with no README.
2. Run these commands in this folder:

   ```powershell
   git init -b main
   git add .
   git commit -m "AI portfolio"
   git remote add origin https://github.com/siman22/ai-portfolio.git
   git push -u origin main
   ```

3. On GitHub, open the repository's **Settings → Pages**. Set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then click **Save**.
4. After about a minute the site is live at **https://siman22.github.io/ai-portfolio/**. Submit that link.

To update the site, edit the files, then run `git add .`, `git commit -m "Update"` and `git push`. The site refreshes within a minute.

## Adding a project

1. Copy one of the files in `projects/`, for example `gsm-noop.html`, and edit the text.
2. In `index.html`, copy the commented-out card template at the end of the grid, remove the comment markers and fill it in.
3. Update the "previous" and "next" links at the bottom of the neighbouring pages.

## Before the exam

- `projects/pc-builder.html` uses the **preliminary** experiment results from 28 December. Update the table once the hand check is done, and add a link to the live app if you deploy it.
- Check that both linked repositories are public: `ai-interview-simulation` and `pc-builder-dk`.
- Cases 1–3 have no public code repository, so their pages link to the reports only. You can add repositories later and link them from each page's file buttons.
