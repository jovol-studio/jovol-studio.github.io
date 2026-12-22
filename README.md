# JovoL Studio

## License

The home-page source code is licensed under the [MIT License](LICENSE), copyright © 2026 JovoL Studio. The separate apps linked from this page retain their own licenses. App icons and third-party materials retain their existing rights and license terms.

The home page for the JovoL Studio app collection, hosted at https://jovol-studio.github.io/.

Follows WeatherSnap's static site structure: `index.html`, `site.webmanifest`, `assets/index.css`, and `assets/icons/`. No build step, JavaScript, or external dependencies are required. `JovoL-v3.png` is the original source for the home page, favicon, and home-screen icons. App icons are local copies of each app's existing 192px icon, stored in `assets/apps/`.

The centered app grid shows five apps per row on desktop, three on smaller screens, and two on narrow phones. It grows into new rows automatically.

## Run locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. App links use production root paths (for example, `/weather-snap/`); these destinations are served by separate GitHub Pages repositories, so they will not resolve when serving only this home page locally.

## Add an app

1. Copy the app's icon into `assets/apps/<app-slug>.png`.
2. Append an `<li>` to `.app-grid` in `index.html`, following an existing entry. Set its link to `/<app-slug>/`, image to the new local icon, and visible name to the app's name.

No grid layout changes are needed. Refresh the copied icon if an app's branding changes.

## Hosting

Publish this repository's root with GitHub Pages. The manifest supplies standalone launch metadata and home-screen icons; this site does not provide offline caching.
