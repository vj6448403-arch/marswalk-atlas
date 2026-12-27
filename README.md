# MarsWalk Atlas

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**NASA Space Apps Challenge — Interplanetary Survival Guide: Martian Map.**

A layered, integrated view of a Martian landing site that helps future crews plan a Marswalk: real NASA map tiles, a live Mars clock, an EVA route checker (distance, time, daylight, hazards, and radiation dose), and rover imagery in one screen.

## Quick start

```bash
git clone https://github.com/vj6448403-arch/marswalk-atlas..git
cd marswalk-atlas.
npm install
npm start          # http://localhost:3000 (needs internet for NASA tiles and APIs)
npm test
```

Optional NASA API key (free at [api.nasa.gov](https://api.nasa.gov)):

```bash
NASA_API_KEY=yourkey npm start
```

Optional Docker run:

```bash
docker build -t marswalk .
docker run -p 3000:3000 marswalk
```

## What's integrated

| Layer / Feature | Source | Status |
|---|---|---|
| Elevation color relief | MGS MOLA via Mars Trek WMTS | Real tiles |
| Color mosaic | Viking MDIM 2.1 via Mars Trek WMTS | Real tiles |
| Perseverance traverse | Mars 2020 MMGIS GeoJSON (proxied) | Real, shown if the feed responds |
| Imagery | Mars Rover Photos API, NASA Image and Video Library | Real |
| Mars time, season, sunrise/sunset | Mars24 algorithm (Allison & McEwen, 2000) | Computed; unit-tested against Curiosity landing (`Ls 150.7`) |
| Science targets & hazards | CRISM-informed, hand-placed near Jezero delta | Illustrative |
| EVA parameters | `2.5 km/h` walk speed, `20 min` stops, `8 h` EVA, `0.67 mSv/day` | Editable assumptions in the UI (speed, limit) |

## API endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/sites` | Candidate sites, targets, and hazards |
| `GET` | `/api/clock?lat=&lon=` | Local solar time, `Ls`, season, sunrise/sunset, dust-season flag |
| `POST` | `/api/route/analyze` | Takes `{ points: [[lat, lon], ...], siteId, startLtst, speedKmh, evaLimitH }` and returns distance, EVA time, return time, sunset margin, hazards, dose, and verdict |
| `GET` | `/api/photos?rover=` | Latest Perseverance or Curiosity photos (cached) |
| `GET` | `/api/images?q=` | NASA Image Library search (cached) |
| `GET` | `/api/traverse` | Perseverance traverse GeoJSON (cached) |

## Architecture

```text
Browser (Leaflet, EPSG:4326)  <->  Express API (server.js)  <->  lib/mars.js (time, geodesy, analysis)
              |                                                  lib/sites.js (sites, targets, hazards)
              +-- NASA Mars Trek tiles                           NASA APIs via cached, fail-safe proxies
```

## Known limitations

- Radiation dose ignores suit shielding and solar events — not for real mission planning.
- Science targets and hazards near Jezero are illustrative rather than flight-certified data.

## Demo script (3 min)

1. Open **Jezero** and toggle the **MOLA**, **Viking**, and **Perseverance traverse** layers.
2. Show the **Mars clock**: local solar time, sunset, season, and dust-storm flag.
3. Click **Suggested route** to inspect duration, return time, sunset margin, and dose — then drag the start time to `16:00` to see the verdict fail.
4. Extend the route into the dune hazard to trigger the warning.
5. Switch site to **Gale** to show the same clock and imagery at another landing site.
6. Wrap up with roadmap ideas: HiRISE slope maps, live MEDA weather, multi-day sol planning, and offline tile caching.

## Extension ideas

- Slope and rock-abundance cost map with auto-routing
- Live MEDA temperature and dust telemetry
- Communication line-of-sight to a relay orbiter
- Oxygen and battery consumption modeling
- Shareable route links and offline tile caching

## License

See [LICENSE](LICENSE).

---

**Author:** [Vaishnavi Jain](https://github.com/vj6448403-arch) · [LinkedIn](https://www.linkedin.com/in/vaishnavi-jain-27264537b)
