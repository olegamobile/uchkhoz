# Снежки · Snowball fight in Novyi Uchkhoz

[Русская версия](README.ru.md)

A light first-person browser game: it is the evening of 31 December in the village of
Novyi Uchkhoz (Leningrad Oblast, 59.543 N 29.932 E) and two yards throw snowballs at each
other. Everything happens outdoors; the village layout follows the real place.

The whole game is one self-contained file, `index.html` (about 700 KB, no network needed).

## Play

**On a computer:** double-click `index.html`. Any recent Chrome, Edge, Firefox or Safari.

**On a phone:** local HTML files usually do not run scripts on phones, so serve the folder
from the computer and open it over Wi-Fi:

```sh
cd game
python3 -m http.server 8000
# on the phone, same Wi-Fi:  http://<computer-ip>:8000
```

Or upload `index.html` to any static host.

### Modes

- **Играть** — two teams (your yard by the New Year tree vs. the yard inside the former
  military town), first to 25 hits or 5 minutes.
- **Просто погулять** — walk mode: nobody attacks, no score, snowballs still work.

### Controls

| | Keyboard and mouse | Touch (hold the phone in landscape) |
|---|---|---|
| Move | `W A S D`, `Shift` to run | left half of the screen (stick; push fully to run) |
| Look | mouse | drag on the right half |
| Throw | left button — hold to throw harder | hold and release **❄** |
| Make snowballs (up to 5) | right button or `R` | **＋** |
| Jump | `Space` | **⇧** |
| Pause / sound | `Esc` / `M` | **❙❙** |

## What is in the world

- Houses, roads and points of interest from OpenStreetMap; relief from SRTM; tree positions
  from satellite imagery. Fence line, gates, sheds, house entrances and house colours were
  traced from the Yandex map and from Yandex / Google street panoramas.
- The former military town (houses 10+) behind a concrete fence, with a hole in the fence
  opposite house 23 and three gates. The main checkpoint has grey steel gates with a star,
  a walk-through passage for people, a phone booth and a sentry who opens the gate for cars.
- New Year tree with garlands and a music box, IS-2 tank memorial, bus stop with a PAZ bus
  (route 525), playgrounds, hockey box, ravine by the garages, bins by house 25.
- Kids on two teams (bots), grown-ups walking about (they scold you for snowballs), a dog,
  parked cars, and cars driving on the highway and through the town. A car flashes its
  lights if you stand in its way, then honks, and waits until you move.

Some details are reconstructions rather than surveyed facts: the gates follow the owner's
description and one small photo, and panorama coverage ends near houses 12/23, so the hole,
the bins and the entrances of house 25 are placed from the map and from memory.

## Build

Requires Node.js.

```sh
npm install        # three.js and esbuild
node build.mjs     # bundles src/main.js into index.html
```

`build.mjs` bundles the sources with esbuild and inlines the result into
`src/index.template.html`, writing `index.html`.

## Source layout

| File | What it does |
|---|---|
| `src/main.js` | renderer, sky, player, input (mouse, keyboard, touch), snowballs, HUD, minimap, round logic, main loop |
| `src/town.js` | builds the village: houses, fence and gates, props, bus, parked cars, lamps, trees |
| `src/terrain.js` | height field (SRTM + snowbanks, ravine), ground texture |
| `src/phys.js` | collisions, line of sight, navigation grid and A* path finding |
| `src/chars.js` | kids (bots and their AI), grown-ups, the dog |
| `src/traffic.js` | moving cars, their routes, the checkpoint gate and the sentry |
| `src/audio.js` | synthesised sound effects and the music box (WebAudio, no audio files) |
| `src/util.js` | mesh builder, geometry helpers, canvas textures, random numbers |
| `src/world.js` | generated map data (buildings, roads, trees, elevation) — do not edit by hand |
| `src/index.template.html` | page markup, menu, HUD and CSS |

Local coordinates: origin at 59.5430 N 29.9320 E, `x` is metres east, `z` is metres south.

## Debug URL parameters

| Parameter | Effect |
|---|---|
| `?walk` | start in walk mode |
| `?auto=1` | run without pointer lock (for automated tests) |
| `?shot=x,z,yawDeg,pitchDeg,height` | fixed camera at a point, simulation running, no menu |
| `&hud=0` | hide the HUD |
| `&touch` | force touch controls on a desktop browser |

`window.__g` exposes the game state (player, fighters, adults, traffic, town, phys) in the console.

## Credits

- Map data © OpenStreetMap contributors (ODbL).
- Elevation: SRTM.
- Rendering: [three.js](https://threejs.org/).
- Music box tune: «В лесу родилась ёлочка» (public domain).
