# Max Åkerblom – GIS portfolio

Static site for GitHub Pages. No build step: plain HTML, CSS and a few lines of JavaScript.

## Structure

```
index.html                      Home: intro, projects, about, contact
projects/keuruu-flood.html      Flood susceptibility project page
projects/helsinki-ndvi.html     Helsinki NDVI project page
projects/helsinki-green-access.html  Helsinki green space access project page
assets/css/style.css            All styles; colours are variables at the top
assets/img/keuruu/              Map images (web JPGs + full-resolution JPGs)
assets/img/helsinki-ndvi/       Map images for the NDVI project
assets/img/helsinki-green/      Map images for the green space project
.nojekyll                       Tells GitHub Pages to serve files as they are
```

## Before publishing

Search for `EDIT:` in the HTML files and fill in:
- your About text (index.html)
- your email, LinkedIn and GitHub addresses (index.html)
- optionally a link to the full report PDF (projects/keuruu-flood.html)

## Publish on GitHub Pages

1. Create a repository named `<your-username>.github.io`.
2. Upload all files in this folder to the repository root.
3. Settings → Pages → Source: Deploy from a branch → `main` / root.
4. The site appears at `https://<your-username>.github.io` within a minute or two.

## Adding a new project

Copy `projects/keuruu-flood.html`, rename it, change the text and images,
and add a new `<article class="project-feature">` block to the Projects section of `index.html`.
