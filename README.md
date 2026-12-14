# Student Nexus

A static campus website prototype built with HTML, Tailwind CSS and JavaScript. The project brings campus imagery, navigation and an About page into a small browser-based demo.

## Preview locally

From the repository root, start a local static server with Python 3.

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Open [the home page](http://127.0.0.1:8080/) and [the About page](http://127.0.0.1:8080/about-us.html). Use Ctrl+C to stop the server. No package installation or environment file is needed.

## Source guide

- [index.html](index.html) contains the landing page and Tailwind CDN configuration.
- [about-us.html](about-us.html) provides the secondary page.
- [script.js](script.js) contains slide navigation logic.
- [style.css](style.css) and the image files provide local assets.

## Known limitations

The home page references `styles.css`, while the checked-in file is named `style.css`. Tailwind also requires network access. When reviewing the layout, check the browser network panel for missing assets and test the carousel at narrow widths. The repository contains static pages only.
