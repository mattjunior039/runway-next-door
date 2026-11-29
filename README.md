<div align="center">

# ✈️ Runway Next Door

### How we'll fly in 2050

**On-demand, 30-seat hybrid-electric flights from the paved runway already in your neighborhood.**

<br>

[![Award: $5,000 from RTX](https://img.shields.io/badge/🏆_Award-%245%2C000_from_RTX-FFB81C?style=for-the-badge&labelColor=0B1A2E)](#-recognition)
[![Live demo](https://img.shields.io/badge/Live_Demo-Open_the_map-19E6C1?style=for-the-badge&labelColor=0B1A2E)](https://mattjunior039.github.io/runway-next-door/)
[![Video](https://img.shields.io/badge/Video-Watch_on_YouTube-FF0000?style=for-the-badge&labelColor=0B1A2E&logo=youtube&logoColor=white)](https://youtu.be/_1ZQSwRxlYg)

</div>

---

## 🏆 Recognition

> **Awarded $5,000 by RTX** for the Runway Next Door project.

---

## 🎥 Demo

[![Runway Next Door video demo](https://img.youtube.com/vi/_1ZQSwRxlYg/hqdefault.jpg)](https://youtu.be/_1ZQSwRxlYg)

**Try it yourself:** [mattjunior039.github.io/runway-next-door](https://mattjunior039.github.io/runway-next-door/)

---

## The idea

Almost all US air travel goes through about **95 large hub airports**, so most people drive a long way, then wait in long security lines, to fly somewhere they could have reached faster.

Meanwhile, the country already has **2,892 civil paved runways of 3,600 ft or more**, which is long enough for a regional aircraft. Most of them have no airline service at all.

Runway Next Door imagines a 2050 network of small hybrid-electric aircraft (the concept **NX-30**: 30 seats, regional-turboprop speed, no hub queues) flying point to point between those local runways.

| | Today: 95 large hubs | 2050: 2,892 local runways |
|---|:---:|:---:|
| Americans within 10 miles | **23%** | **75%** |
| Median distance to nearest | 23.4 mi | **6.8 mi** |

*Based on all 84,414 US Census 2020 tracts (331 million people).*

---

## What the app does

- **Find My Runway:** enter any US address to see your closest usable runway and how much closer it is than the nearest hub.
- **Plan a 2050 Trip:** compare driving, today's hub airlines and an NX-30 flight door to door, including time and CO₂ per passenger.
- **Coverage:** switch between today's hub network and the 2050 runway network, and see how many Americans each one covers.
- **50 Routes Nobody Flies:** **14,648** US city pairs have no nonstop flight today, yet a Runway Next Door flight would save an hour or more on each. This tab maps the top 50.

---

## How it's built

- Plain **HTML, CSS and JavaScript** with no build step, hosted on GitHub Pages
- **Leaflet** for the interactive map
- **OurAirports** runway and airport data, filtered to public civil paved runways of 3,600 ft or more
- **US Census 2020** tract population centers for the coverage analysis
- **OSRM** for road routing and **Nominatim / OpenStreetMap** for address search, with an offline fallback so the demo always works
- **EPA GHG Emission Factors Hub** for CO₂ estimates

All model assumptions and sources are listed in the app under **Plan a 2050 Trip → Assumptions & sources**.

### Run locally

```bash
git clone https://github.com/mattjunior039/runway-next-door.git
cd runway-next-door
python3 -m http.server 8000
# open http://localhost:8000
```

---

<div align="center">

Created by **Matthew Flowerhill** · Whitney High School

</div>
