# Museispårvägen Malmköping – Spårvagnssimulator

A single-file tram simulator (open `index.html` in any browser) of the heritage
tramway Museispårvägen Malmköping: the ~2.6 km single-track line from the
turning loop at **Malmköping** to the turning loop at **Hosjö**, with its real
stops and passing loops.

## Line (all stops, south → north)

| # | Stop | Note |
|---|------|------|
| 1 | Malmköping | vändslinga (turning loop) |
| 2 | Signalgränd | traffic point, no platform |
| 3 | Upplandskubben | |
| 4 | Trumslagarskogen | mötesplats (passing loop) |
| 5 | Malmakvarn | |
| 6 | Udden | |
| 7 | Östersjön | mötesplats (passing loop) |
| 8 | Hosjö Gård | |
| 9 | Hosjö | vändslinga (turning loop) |

The map shows the line along the old Stålboga–Skebokvarn railway, both passing
loops (drawn sidings at Trumslagarskogen and Östersjön), the two turning loops,
lake Östersjön, Riksväg 55-style road and surrounding forest.

## Controller (classic series–parallel resistance handle)

**9 speed notches**
- Notches 1–4: motors in **series** — power cuts out at **25 km/h** (full power in series = 25 km/h)
- Notches 5–9: **parallel / full speed** — up to **60 km/h** (notch 9 = full)

**5 brake notches**
- B1–B2: electric brake, **only a small difference at the start** (gentle)
- B3: mechanical service brake
- B4: strong brake
- B5: emergency brake

## Keys

| Key | Action |
|-----|--------|
| `W` / `↑` | notch up (toward power) |
| `S` / `↓` | notch down (toward brake) |
| `R` | change direction (only when stopped) |
| `Space` | open doors at a stop (boarding) |
| `B` | bell |
| `M` | sound on/off |
| `H` | help screen |

## Features

- Follow-cam map view + full-line minimap with live tram position
- Analog speedometer with the 25 km/h series limit marked
- Next-stop indicator, served-stop counter, odometer
- Stop arrival/dwell logic — stop within 18 m, open doors, board, go
- Motor hum audio (WebAudio) with pitch following speed
- Passing loops and turning loops drawn at both ends

Based on real facts about [Museispårvägen Malmköping](https://www.muma.se/banan/).
