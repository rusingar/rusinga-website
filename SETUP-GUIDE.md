# Getting your website online: step-by-step guide

You'll do Part 1 once (about an hour). After that, updating the site takes about 2 minutes (Part 3).

---

## Part 1: See the site on your own computer

**1. Make sure you have RStudio 2022.07 or newer.** Newer RStudio versions come with Quarto built in, so you don't need to install anything else. (Check under *Help → About RStudio*. If yours is older, download the latest RStudio from posit.co.)

**2. Unzip the folder** `rusinga-website` somewhere permanent, e.g. `Documents/rusinga-website`. Don't leave it in Downloads.

**3. Open the project.** Double-click `rusinga-website.Rproj`. RStudio opens with the project loaded.

**4. Preview the site.** In the top-right pane, click the **Build** tab, then **Render Website**. A preview opens in the Viewer or your browser.

*Alternative:* click the **Terminal** tab (next to Console) and type `quarto preview`, then press Enter.

**What's in the folder:**

| File | What it is |
|---|---|
| `_quarto.yml` | Site settings: title, menu, links |
| `index.qmd` | Home / About page |
| `research.qmd` | Research and papers |
| `teaching.qmd` | Teaching |
| `cv.qmd` | CV page (shows your PDF) |
| `styles.scss` | Colours and fonts |
| `files/` | Put your PDFs here |
| `images/` | Put your photo here |
| `docs/` | The finished website (created automatically, don't edit) |

---

## Part 2: Put it online with GitHub Pages (free)

**1. Create a GitHub account** at github.com. Pick your username carefully: your site address will be `https://USERNAME.github.io`. For example, `rekairusinga` would give you `rekairusinga.github.io`.

**2. Install GitHub Desktop** from desktop.github.com and sign in. It's a point-and-click app, so you don't need any Git commands.

**3. Render the site once** (Part 1, step 4) so the `docs` folder exists.

**4. Add the folder to GitHub Desktop:** *File → Add local repository →* choose your `rusinga-website` folder. It will say this isn't a repository yet: click **create a repository**, then **Create repository**.

**5. Publish it:** click **Publish repository**.
- Name: `USERNAME.github.io` (with your real username, e.g. `rekairusinga.github.io`)
- **Untick "Keep this code private."** Free GitHub Pages needs a public repository.

**6. Turn on GitHub Pages:** on github.com, open your repository, then go to **Settings → Pages**.
- Source: **Deploy from a branch**
- Branch: **main**, folder: **/docs** → **Save**

**7. Wait 1–2 minutes**, then go to `https://USERNAME.github.io`. Your site is live.

**8. Finish up:** in `_quarto.yml`, replace `YOUR-GITHUB-USERNAME` with your username.

---

## Part 3: Updating the site (every time)

1. Edit a `.qmd` file in RStudio and save.
2. **Build → Render Website.**
3. In GitHub Desktop, write a short note (e.g. "Added new paper"), click **Commit to main**, then **Push origin**.
4. The live site updates within a minute or two.

---

## Your to-do list before the job market

- [ ] Download your CV from Overleaf, rename it `Rusinga_CV.pdf`, put it in `files/`
- [ ] Add your job market paper title, abstract and PDF (`research.qmd`, `files/Rusinga_JMP.pdf`)
- [ ] Add a professional headshot (`images/profile.jpg`), then uncomment the `image:` line in `index.qmd`
- [ ] Add your email and Google Scholar link (uncomment lines in `index.qmd` and `_quarto.yml`)
- [ ] Add years to each role in the Experience list (`index.qmd`)
- [ ] Fill in courses on `teaching.qmd`
- [ ] Optional: buy a custom domain (e.g. `rekairusinga.com`, about $12–20/year) and connect it under **Settings → Pages → Custom domain**

## Editing tips

- Lines starting with `#` in `_quarto.yml` are switched off. Delete the `#` to switch them on. Indentation (spaces) matters in that file, so keep it lined up.
- Text between `<!--` and `-->` in `.qmd` files is a hidden note to you and won't show on the site.
- `## Heading` makes a section heading, `**bold**` makes bold text, and `[text](link)` makes a link. It's the same Markdown you may know from R Markdown.
- To change the accent colour, edit `$accent` at the top of `styles.scss`.
