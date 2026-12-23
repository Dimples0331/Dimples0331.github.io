# Campus Website

A static campus website built with plain HTML, CSS and multimedia resources.
This project is the result of Experiments 1-12 of the Website Programming course,
and is deployed with GitHub Pages.

## Live site

Published at: **https://dimples0331.github.io**

## Project structure

```
campus-website/
├── index.html                 # Home page (entry file, required by GitHub Pages)
├── campus-info.html           # Exp 5: lists, tables, iframe  + Exp 7-11 CSS
├── text-formatting.html       # Exp 3: text formatting tags
├── multimedia.html            # Exp 4: image, audio, video
├── registration-form.html     # Exp 6: form controls
├── submit-form.html           # Exp 6: form submission target
├── login.html                 # Exp 6: login page linked from the form
├── about.html / contact.html  # supporting pages
├── css/styles.css             # Exp 7-11: external stylesheet
├── images/                    # logo.png, campus.jpg
├── audio/                     # school_anthem.wav
├── video/                     # campus_tour.mp4
└── js/                        # reserved for future scripts
```

## Experiments covered

| Exp | Topic | Where |
| --- | --- | --- |
| 1 | Development environment and project structure | project root |
| 2 | HTML basics | index.html |
| 3 | Text formatting tags | text-formatting.html |
| 4 | Multimedia tags | multimedia.html |
| 5 | Structural tags (list, table, iframe) | campus-info.html |
| 6 | Form tags | registration-form.html, login.html |
| 7 | CSS basics (inline / internal / external) | campus-info.html, css/styles.css |
| 8 | CSS box model | css/styles.css |
| 9 | CSS text styles | css/styles.css |
| 10 | CSS layout (display, position, float) | css/styles.css, campus-info.html |
| 11 | CSS transform and animation | css/styles.css, campus-info.html |
| 12 | Deployment with GitHub Pages | this repository |

## Local preview

Open `index.html` in a browser, or start a local server:

```bash
python -m http.server 8000
```