# Photo Showcase

An HTML-only multimedia gallery created for the [roadmap.sh Photo Showcase project](https://roadmap.sh/projects/photo-showcase).

## Overview

This project practices accessible image markup and native HTML video playback using semantic HTML5, without CSS or JavaScript. The page contains a gallery of football celebrations, Brooklyn Bridge photographs, a sign-ups chart, a decorative image, and a video example.

## Features

- Semantic page regions using `header`, `main`, and `footer`.
- At least six images with `src`, alternative text as appropriate, and explicit `width` and `height` attributes.
- Three or more `figure` / `figcaption` pairs.
- An example of a decorative image using `alt=""`.
- A native HTML `video` element with controls, a poster image, and fallback text.
- Optional embedded YouTube video using an `iframe` (may require HTTP hosting and may be unavailable because of YouTube embed restrictions).
- Basic page metadata including `title`, character encoding, and viewport.

## Run locally

1. Clone or download this repository.
2. Keep `photo-showcase.html` and its referenced media files together, or update their `src` paths to match your folder structure.
3. Open `photo-showcase.html` in a browser. For reliable embedded-media testing, serve the folder over HTTP with VS Code Live Server or `python -m http.server 8000`.

No build tools, CSS, or JavaScript are required.

## Notes

- The YouTube iframe is an optional addition; the native `video` element is the exercise requirement.
- The local video and poster will only appear if `intro.mp4` and `intro-cover.jpg` are present.
- Browser support for `.jxl` images varies; test it in your target browsers.
- Images are included for HTML practice. Respect the copyright and licensing terms for any media shared publicly.

## Project links

- [roadmap.sh assignment](https://roadmap.sh/projects/photo-showcase)
- [HTML Fundamentals](https://roadmap.sh/packs/html)

## Author

Mamadou MAREGA — [GitHub: doudoumarega](https://github.com/doudoumarega)
