# Russian Travel

**An adaptive photo guide to places, landscapes and journeys across Russia.**

[Open the website](https://goldlexx.github.io/russian-travel/) · [Русская документация](README.md)

![Project preview](docs/interface.jpg)

## About

Russian Travel is a static editorial page about travelling across Russia. It combines photography, short destination stories, links for further reading, a photo grid and embedded video sections.

The layout adapts to different screen sizes: multi-column sections turn into a vertical flow on smaller devices.

## Features

- Introductory section with a large photograph and caption.
- Responsive photo grid.
- Destination cards with images, descriptions and external links.
- Video and traveller-review sections.
- Locally stored images and fonts.

## Technology

- HTML5 for semantic page structure.
- CSS3, Grid, Flexbox and media queries for responsive layout.
- BEM naming and file organization for styles.
- Local assets stored in the repository.

Main markup is in `index.html`. Component styles are organized in `blocks/` and imported through `pages/index.css`.

## Run locally

No build step or npm dependencies are required.

```sh
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Deployment

The static website is published through GitHub Pages. The deployment workflow is located at `.github/workflows/deploy.yml`.

## Project status

A completed static frontend learning project. The page has no backend or user accounts.
