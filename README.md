# Natural Shield · operator dashboard (demo build)

A static build of the Natural Shield operator dashboard (Greece – Türkiye Hackathon 2026), from
`naturalsh/OPERATOR-JOINT-DASHBOARD` at commit `bd6e4de` (2026-11-29). Only the built site is here,
not the source.

**Open it:** https://pro56john.github.io/natural-shield-demo/

> Decision-support prototype. A human operator confirms every decision. It is not an evacuation
> order or a dispatch system; follow official instructions (112 / AFAD / ΓΓΠΠ).

## What works in this build

| Event | Status |
|---|---|
| Wildfire Marmaris (June 2022 replay) | Works. Fire data and streets are real; caller reports are synthetic. |
| Earthquake Hatay (Defne, 9 Feb 2023 practice) | Works. Road results are the drone team's model output; calls are invented. |
| Flood Thessaly (Storm Daniel, 6–10 Sep 2023 practice) | Works. Water and closed roads from Copernicus EMS satellite maps (EMSR692); gauge readings and calls are practice data. |
| Live calls | Empty. It needs the team's hub and voice agent, which are not part of this build. |

Without the hub, decisions stay in the browser tab and are lost on reload.

## Data and licences

- Streets, stations, basemap: © OpenStreetMap contributors (ODbL 1.0); © OpenMapTiles; tiles by OpenFreeMap.
- Fire detections: NASA FIRMS (VIIRS, MODIS); Copernicus Sentinel-2 and Sentinel-3 data (2022).
- Weather: Open-Meteo.com (CC BY 4.0).
- Hatay drone photo map: "Hatay - Defne - Elektrik Mah." by Help.NGO via OpenAerialMap (CC BY 4.0).
- Flood extent: Copernicus Emergency Management Service (EMSR692), © European Union. Gauge places and peaks: Dimitriou et al. 2024 (Water 16, 980).
- Icons: Material Symbols (Apache-2.0). Look: Astro UXDS (MIT). Font: Roboto.
