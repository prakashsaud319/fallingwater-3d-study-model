# Fallingwater in 3D — Interactive Study Model

An interactive 3D study model of **Fallingwater** (Frank Lloyd Wright, 1935–39, Bear Run, Pennsylvania), modelled procedurally in code with Three.js — the digital companion to a physical architectural study model of the same house.

**Open `index.html` in any modern browser — no build step, no server needed.**

## What's in the model

- Rough sandstone core and chimney mass
- Three stacked cantilevered concrete terraces ("trays") with parapets, plus side and guest-house terraces
- Glass wall bands with red-brown steel sash frames and flat roof slabs
- The suspended stair down to the stream
- Rock ledges, a two-tier animated waterfall with foam and drifting mist, and the Bear Run stream with an entry bridge
- A surrounding forest of low-poly trees

## Explore it

- **Orbit / zoom / pan** — drag, scroll or pinch
- **Camera flights** — "From the falls", "Front elevation", "Aerial", "Stream level" preset views
- **Auto-rotate** toggle for a hands-free turntable
- **Exploded view slider** — pulls the house apart layer by layer to reveal how it is stacked
- **Layer toggles** — Terraces · Stone core · Glass & roofs · Waterfall · Landscape
- **Study notes** — five guided notes that fly the camera to a feature, highlight it, and explain Wright's design decision (organic architecture, the cantilever, the stone core, water, and the inside-outside relationship)
- **Key-facts panel** — architect, dates, location, materials

## Why this project

Fallingwater is one of the set texts of architectural study: the cantilevered trays anchored to a vertical stone core, the house placed *over* the waterfall rather than facing it, and horizontal lines echoing the rock strata. Building it in code — dimension by dimension, tray by tray — is a way of studying those decisions from the inside, and of turning a one-off physical study model into something anyone can explore in a browser.

## Tech

- Single self-contained HTML file
- Three.js (bundled) with OrbitControls; all geometry generated procedurally — no external model files

## Author

**Prakash Saud** — B.Arch. student (3rd semester), Far Western University, School of Engineering, Mahendranagar, Nepal.
Portfolio: https://prakash-saud-portfolio.vercel.app/
