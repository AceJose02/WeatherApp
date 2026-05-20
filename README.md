# 🌤️ Tiny Weather

A lightweight, single-file weather app powered by the free [Open-Meteo](https://open-meteo.com/) API — no API key required.

## Features

- **Current conditions** — temperature, feels-like, wind speed, and humidity
- **7-day forecast** — daily high/low with weather icons
- **24-hour hourly forecast** — scrollable hourly breakdown
- **City search** — geocode any city worldwide and pick from matching results
- **Geolocation** — one-click weather for your current position
- **°C / °F toggle** — switch units at any time; data refetches automatically
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript in a single file

## Usage

Just open `WeatherApp.html` in any modern browser — no build step, no server, no install needed.

```bash
open WeatherApp.html   # macOS
start WeatherApp.html  # Windows
xdg-open WeatherApp.html  # Linux
```

On load the app defaults to **Memphis, TN** as a starting location.

## Searching for a City

1. Type a city name in the search box (e.g. `Tokyo`, `Paris`, `Cape Town`)
2. Press **Search** — a list of matching locations appears
3. Click any result to load its forecast

## APIs Used

| API | Purpose | Docs |
|-----|---------|------|
| [Open-Meteo Forecast](https://open-meteo.com/) | Current weather + hourly/daily forecast | [Docs](https://open-meteo.com/en/docs) |
| [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api) | City name → latitude/longitude | [Docs](https://open-meteo.com/en/docs/geocoding-api) |

Both APIs are free and require no authentication.

## Weather Code Reference

Weather conditions are mapped from [WMO weather interpretation codes](https://open-meteo.com/en/docs#weathervariables) (e.g. `0` = Clear sky, `95` = Thunderstorm) to human-readable labels and emojis.

## Browser Compatibility

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Geolocation requires HTTPS or `localhost` in most browsers.

## License

MIT — do whatever you like with it.
