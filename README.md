# Berowra Weather

A live weather dashboard for a private weather station in Berowra, NSW. It is a single `index.html` served by GitHub Pages at https://itchytriggafinga.github.io/berowra-weather/.

## What it shows

- Current conditions from the station: temperature, humidity, wind, pressure, rain, UV and solar.
- Recent and daily charts for temperature, wind, pressure and rain.
- Sunrise, sunset and moon phase, plus a three-day tide graph.
- A six-day forecast from the Ridge outlook (`https://ridge-pi.vercel.app/outlook`), falling back to Open-Meteo if Ridge is unavailable.

## How the station data is loaded

The station publishes plain-text files over HTTP, which a browser on an HTTPS page cannot read directly. The page tries these sources in order:

1. A custom CORS proxy.
2. The station directly (works only where the browser allows it).
3. A public CORS proxy (allorigins).

If one source fails, the next is tried. Two public proxies that stopped working (api.codetabs.com and corsproxy.io) were removed.

## Local use

Serve the folder over HTTP, for example `python3 -m http.server`, and open `index.html`. Add `?debug` to the URL for extra logging in the console.
