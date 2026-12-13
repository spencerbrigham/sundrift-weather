# Sundrift, a weather app.

Search by city or town and choose the right region. Drag across the illustrated sky or select an hour to explore the forecast. Choose any of seven local dates and use Now to return. The arrow keys move between hours. Scroll below the forecast for details and retrieval time.

**Hometown** is optional. Set, replace or remove a single city. The link contains its public place ID in a URL fragment. Anyone you give the link to can see the city. A link takes precedence over this browser’s saved ID without overwriting it. If storage is blocked, bookmark the link. Clearing the setting cannot revoke copies of a link.

**Dictation** starts only when you tap the microphone. The browser may process audio through its speech service. Review the editable text and tap Search. If unavailable, use your keyboard mic or type. Sundrift stores no audio, accounts or search history.

## Data and privacy

Weather estimates come from [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Times are localized, values rounded and converted, and daily ranges derived from hourly data. The illustrated scene is symbolic. Use official sources for warnings.

Place data comes from [GeoNames](https://www.geonames.org/) via [Open-Meteo geocoding](https://open-meteo.com/en/docs/geocoding-api) under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Searches go directly to Open-Meteo, along with city IDs for hometown lookups and coordinates for selected forecasts. Network providers and the host can see connection details including IP addresses.

This is an ad-free personal, noncommercial project. Free API use is subject to [terms](https://open-meteo.com/en/terms) and [usage limits](https://open-meteo.com/en/pricing). Requests with many variables can count as multiple calls. Coverage and availability vary.

## Run

Serve this folder from a static HTTPS host, or use a local web server for development. No build step, keys, environment variables, proxy or database are required. GitHub Pages can serve the root of the main branch directly.
