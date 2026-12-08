# Dashboards at Statistics Norway

Guides on dashboards at Statistics Norway (parts A–E), with figures and fillable worksheets for the course “Data visualisation and dashboards”. This is the English translation of [ssb-dashbord](https://github.com/thomasbjornskau/ssb-dashbord).

> **Draft.** The guides have not been adopted as guidelines at Statistics Norway.

## Contents

| Folder or file | What |
|---|---|
| `docs/a-why.md` … `docs/e-building-the-prototype.md` | The five guides, one document per part. Appendix B1 is in `docs/b1-nine-purposes.md` |
| `docs/figures/` | The concept figures as SVG (1920 × 1080), named by figure number |
| `docs/course/` | The course overview and the twelve worksheets, with the sheets as SVG and PNG in `docs/course/ark/` |
| `docs/assets/` | Style (`ssb.css`) and the script that saves and exports the worksheet answers (`ark.js`) |
| `mkdocs.yml` | Site configuration and navigation |
| `.github/workflows/pages.yml` | Builds the site and publishes it to GitHub Pages on every push to `main` |

## Publishing

1. Create a new repository on GitHub and upload the contents of this folder.
2. Go to **Settings → Pages** and choose **GitHub Actions** as the source.
3. Push to `main`. The site appears at `https://<user>.github.io/<repo>/` after a couple of minutes.

The site: https://thomasbjornskau.github.io/ssb-dashboard/

## Viewing the site locally

```
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000.
Web: https://thomasbjornskau.github.io/ssb-dashboard/

## Editing

- **Text:** edit the markdown files in `docs/`. Headings with `#` become the menu on the right.
- **Figure:** replace the SVG file in `docs/figures/` and keep the file name. The caption is in the markdown file.
- **Worksheets:** the fields are HTML inside the markdown files in `docs/course/`. Each field has a key (`data-k`). Do not change the keys once the sheets are in use, or the browser will not find the answers participants have written.

## Worksheets and privacy

Answers are stored in `localStorage` in the participant's own browser. Nothing is sent to GitHub or anywhere else. Participants can download their answers as markdown, take a JSON backup and restore it on another computer. Do not enter information that has not been published.

## About the translation

The text has been translated from Norwegian into British English. Text in the figures has been translated as well, and some labels were shortened to fit the boxes. Statistics Norway's own English terms are used where they exist (StatBank, KOSTRA, the LFS).
