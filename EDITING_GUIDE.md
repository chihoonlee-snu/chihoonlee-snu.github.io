# Website Editing Guide

This guide is designed for routine updates without changing the site's layout.

## Before you edit

- Edit the `.qmd` source files, not the generated `.html` files in `docs`.
- Keep all files saved as UTF-8.
- Store downloadable documents in `files`.
- Use full links beginning with `https://` for external websites.
- Render and review the entire site before publishing.

## Update the homepage

Open `index.qmd` and edit only the text inside the `profile` and `home-main` sections. Keep the lines beginning with `:::` because they control the page layout.

## Add or replace the profile photo

1. Choose a square or portrait photo. A JPG or PNG image at least 800 pixels wide works well.
2. Rename the file to `profile.jpg` and place it in the `files` folder.
3. Open `index.qmd` in Source mode.
4. Find the line containing `![Portrait of Chihoon Lee](files/profile.jpg){.profile-photo}`.
5. Remove the surrounding `<!--` and `-->` comment markers.
6. Render the website and check the crop. The photo is displayed as a circle; adjust `object-position` in `styles.css` if the face is not centered.

To replace the photo later, overwrite `files/profile.jpg` with the new image and render the website again.

## Update profile links

The GitHub, LinkedIn, and Google Scholar links appear both in the top navigation and on the homepage. Update the navigation links in `_quarto.yml` and the homepage links in `index.qmd` if an address changes.

## Edit the Research page

Open `research.qmd`. Publications and manuscripts are maintained together on this page.

### Add a publication

Under `## Publications`, remove the sentence saying that no publications are listed, and add:

```markdown
### 2026

**Paper Title**  
[Chihoon Lee]{.author-name}, Coauthor Name  
*Journal Name*, volume(issue), pages, year.  
[Paper](https://example.com) · [Code](https://github.com/example) · [Data](https://example.com)
```

Use two spaces at the end of a line when you want a line break.

### Add a manuscript

Under `## Manuscripts`, remove the empty-state sentence, and add:

```markdown
### Paper Title

[Chihoon Lee]{.author-name}, Coauthor Name  
Working paper, 2026.

Summarize the research question, method, and main finding in two or three sentences.

[Preprint](https://example.com) · [Code](https://github.com/example) · [Slides](https://example.com)
```

## Add a talk

Open `talks.qmd`, remove the empty-state sentence, and add:

```markdown
## 2026

**Presentation Title**  
Event or Seminar Name · City, Country · Month Day, 2026  
[Slides](https://example.com)
```

## Add teaching experience

Open `teaching.qmd`, remove the empty-state sentence, and add:

```markdown
## Teaching Experience

**Course Name** — Teaching Assistant  
Institution · Spring 2026

Briefly describe your responsibilities and the topics you taught.
```

## Publish a CV

1. Export your CV as a PDF named `cv.pdf`.
2. Place it in the `files` folder.
3. Open `cv.qmd`.
4. Remove the `<!--` and `-->` comment markers surrounding the download button.
5. Replace the placeholder education and experience text with your details.

## Final review checklist

- Every visible sentence is in English.
- Names, dates, affiliations, and links are correct.
- No example text or placeholder link is visible.
- Every navigation item opens the correct page.
- The CV button works if it is displayed.
- The layout is readable on both desktop and mobile.
- `quarto render` completes without an error.
- The updated `docs` folder is included in the commit.
