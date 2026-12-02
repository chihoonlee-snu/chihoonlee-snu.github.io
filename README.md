# Chihoon Lee's Personal Website

This repository contains a personal academic website built with [Quarto](https://quarto.org/) and published with GitHub Pages.

## Quick editing workflow

1. Open `chihuni0922.github.io.Rproj` in RStudio.
2. Open the relevant `.qmd` file and switch to **Visual** mode if you prefer a word-processor-style editor.
3. Edit the text, save the file, and click **Render Website**.
4. Open the generated pages in the `docs` folder and check them.
5. In GitHub Desktop, write a short summary, click **Commit to main**, and then click **Push origin**.

GitHub Pages should be configured to publish from the `main` branch and the `/docs` folder.

## Where to make changes

| File | What it controls |
|---|---|
| `_quarto.yml` | Site title, description, navigation, profile link, footer, and public URL |
| `index.qmd` | Homepage introduction, research interests, and featured links |
| `research.qmd` | Publications and manuscripts on one page |
| `talks.qmd` | Talks and presentations |
| `teaching.qmd` | Teaching experience and materials |
| `cv.qmd` | CV page |
| `files/cv.pdf` | Downloadable CV file |
| `files/profile.jpg` | Homepage profile photo |
| `styles.css` | Colors, typography, spacing, and mobile layout |

Each content page contains a hidden, copy-ready example. Open the file in Source mode to see the text between `<!--` and `-->`, copy it, remove the comment markers, and replace the example details.

For more detailed instructions, see [`EDITING_GUIDE.md`](EDITING_GUIDE.md).

## Preview from a terminal

If Quarto is available in your terminal, run:

```powershell
quarto preview
```

The browser preview refreshes automatically when you save a file. Press `Ctrl+C` in the terminal to stop the preview.

## Build the publishable site

```powershell
quarto render
```

Quarto writes the publishable website to `docs`. Commit both the source files and the updated `docs` folder.

## First-time GitHub Pages setup

1. Open the repository on GitHub.
2. Select **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/docs` folder, then click **Save**.
5. Wait a few minutes for the first deployment and open the URL shown on the Pages settings screen.

This repository should be named `chihoonlee-snu.github.io`. Its public address is:

`https://chihoonlee-snu.github.io/`
