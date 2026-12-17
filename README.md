# Navigation Lab

A traffic simulator that shows how a navigation app picks routes and how traffic reacts. It is a simulator, not a real navigation app, and its numbers are not calibrated to real traffic.

You get two screens:

- **Your car (large, left):** a third-person view from behind your car as it follows the app's route, with a turn banner, signals, crosswalks, speed, speed limit and ETA.
- **Map (small, right):** a top-down road map of about 6 blocks around your car. "Expand map" shows the whole 16 x 16 city and is where you set a destination and edit traffic.

## Run it

The page is one self-contained HTML file and needs no server.

1. Build it (see "Build" below), or use a built copy of `index2.html`.
2. Double-click `index2.html`. It runs in Chrome, Edge, Firefox or Safari, and works offline.

The page asks Google Fonts for its typefaces. Offline it falls back to system fonts.

## How to use it

1. **Set a destination.** With "Set destination" selected, click an intersection on the map. A green ring means it is far enough away. A red ring means it is too close: it must be more than 8 blocks from your car. Use "Expand map" to see the whole city.
2. **Drive faster or slower.** "Your driving speed" under the car view scales your speed from 40% to 130% of the limit. Other cars can still hold you back.
3. **Change the traffic.** Pick a tool, then click the map:

| Tool | Click | What happens |
| --- | --- | --- |
| Phantom jam | a car | The car brakes hard for the "Brake tap holds for" time, then drives off. Cars behind it brake in a chain. |
| Accident | a road | A wreck blocks that lane for the "Accident lasts" time. Cars queue behind it. |
| Road block | a road | Closes that block in both directions. Click again to reopen. App drivers reroute. |
| Slow or stalled car | a car | Cycles slow (about 9 mph), stalled, then normal. |
| Remove | an edit | Clears it. |

Sliders set the number of cars, the share of other drivers using the app, the traffic data delay, and simulation speed. Buttons: New trip, Pause, Clear all edits, Restart city. After you arrive, a new random trip starts after about 9 seconds.

Your car always uses the app. The "Drivers using the app" slider sets how many other cars do.

## Files

| File | What it is |
| --- | --- |
| `core.js` | The simulation (module `Nav`). No browser code. Road graph, Dijkstra and A* routing, the queue model and the Intelligent Driver Model engines, the app model, signals, and the edit tools. |
| `ui2.js` | The current page: the 3D chase view, the map, the tools, controls and stats. |
| `template2.html` | The current page layout and styles. |
| `build2.sh` | Joins `core.js`, `ui2.js` and `template2.html` into `index2.html`. |
| `ui.js`, `template.html`, `build.sh` | The first four-mode version (pathfinder, live rerouting, crowd, Braess). Builds `index.html`. |
| `test_*.js`, `bench.js`, `measure.js` | Node scripts used to check routing, engines, tools and every number in the documentation. |
| `shot.py`, `func.py`, `shot2.py`, `test2.py`, `test3.py`, `test4.py` | Headless Chrome (Playwright) scripts for screenshots and browser checks. |

## Build

You need Python 3.

```
sh build2.sh
```

This writes `index2.html`.

## Test

You need Node.js.

```
node test_route.js     # A* vs Dijkstra and Bellman-Ford
node test_idm.js       # car-following engine
node test_tools2.js    # wreck, slow driver, brake tap
node test_dest.js      # changing the destination
```

The browser tests need Playwright and Chrome. Edit the Chrome path in the script if yours differs.

## Models

- **Roads:** 17 x 17 intersections, 1,088 one-way links, 200 m blocks. Every fourth street is a 40 mph arterial, the rest are 25 mph streets. Every intersection has a fixed-time signal (60 s cycle).
- **Routing:** Dijkstra and A* (Manhattan distance heuristic) on a binary heap.
- **Cars:** the Intelligent Driver Model (a = 1.5, b = 2.0, T = 1.4, s0 = 2), one lane per direction. The first-version page also had a faster queue model.
- **App:** measured street times, a data delay, a replan interval, and a selfish or city-wide routing policy (kept in the core, not in the current page).

## Limits

- One lane per direction, no lane changes, pedestrians or parking.
- Cars appear at intersection centres.
- An accident is a stopped wreck, not a collision model.
- The phantom jam is weak on this signal-controlled grid, because signals already stop cars. It shows best near the tapped car, with about 800 cars and a long hold on a busy arterial.
- Buildings and the 3D look are for orientation only.
- The app-share results in the documentation come from the first version's queue model and have not been rerun on the detailed-car engine.
