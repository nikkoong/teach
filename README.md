# Learning Path

Nikko's home-lab curriculum: a single self-contained HTML page (`learning_path.html`) with eight courses:

1. Control Certificates
2. How a Refrigerator Works
3. Quant Stats
4. Autonomous Agents
5. How Bagpipes Work
6. Cavitation
7. The Software Development Lifecycle
8. Founder-Led Startup

Open `learning_path.html` in a browser. Offline workflow: save it to iCloud Drive and open with Documents by Readdle on iPhone (Files preview does not run JavaScript).

This repository (`nikkoong/teach`) is private. Muse pushes an updated `learning_path.html` here after every Learning Path change, alongside sending Nikko a fresh copy for his iCloud overwrite.

## Before editing

Pull first (`git pull`) and edit the latest `learning_path.html`. The December 2026 changes below were made directly in this repository, so an edit that starts from an older copy will undo them.

## Changes, December 2026

A pass to fix what an audit of all eight courses found. In short:

- **Whole page:** courses listed in course-number order (Control first); the page remembers the last course, your place in each course and the exercises you've ticked as done (stored in this browser only); "Module N" and "Course N" mentions are links; wide tables scroll sideways on a phone; no web fonts, so it works fully offline; small widget fixes.
- **Control:** corrected module count, basin of attraction and barrier convexity; new linearization section; a tested Python lab starter (box barrier and Lyapunov SDP) with its output; more exercises; linked reading.
- **Refrigerator:** real-vs-Carnot share, sizing arithmetic (design vs average load), thermostat as a hysteresis controller, refrigerant and spec-sheet details checked against the manufacturer's sheet; new barrier exercise.
- **Quant:** three new modules (random walks and Markov chains, continuous puzzles, making markets), a timed drill, confidence intervals and regression, corrected two-envelope problem, three more exercises per module.
- **Agents:** new Module 11 on rolling agents out across an engineering organization; cache-friendly turn order; a runnable ~60-line agent loop (model name read from `AGENT_MODEL`); three diagrams; a dated box for figures that will go stale; corrected comparisons; links.
- **Bagpipes:** sound demos (drones and the just scale, beating, just vs equal temperament, Mixolydian vs major); air-use, accidentals, moisture, bore and Module 16 table corrections; Ode to Joy low-G fold; two diagrams.
- **Cavitation:** venturi figure (~200 kPa), stand-off symbol, clearer E2.2, three diagrams, Versluis 2000 and linked sources.
- **SDLC:** squash-commit hash carried through the pipeline, three new security criteria (AC8–AC10), new Module 15 on agents in the lifecycle, a pipeline diagram, two exercises per module, linked sources.
- **Startup:** force-ranked interest scores and updated totals, tips box and employer check in Module 0, 9.6-month figure, sources described instead of local file paths, links. The course still assumes 5 hours a week; some modules now take longer than that to work through.

## GitHub Pages

`index.html` is a redirect to `learning_path.html` so the project-site root (`https://nikkoong.github.io/teach/`) opens the curriculum. Both pages carry `noindex, nofollow`: unlisted, not access-controlled — anyone with the URL can read it once Pages is enabled.

## Offline (PWA)

Once GitHub Pages is enabled, open `https://nikkoong.github.io/teach/` in Safari once, then Share -> Add to Home Screen. `sw.js` caches `learning_path.html` (network-first, cache fallback), so the home-screen copy opens offline, e.g. on the subway, and refreshes itself when online. The iCloud/Documents by Readdle copy remains the backup if iOS evicts the cache.
