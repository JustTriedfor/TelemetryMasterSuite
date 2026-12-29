# Telemetry Master Suite

[![Tests](https://github.com/JustTriedfor/TelemetryMasterSuite/actions/workflows/tests.yml/badge.svg)](https://github.com/JustTriedfor/TelemetryMasterSuite/actions/workflows/tests.yml)

A SimHub dashboard for **Assetto Corsa** and **Assetto Corsa Competizione** that shows what the car is doing underneath you: body slip angle, understeer and oversteer, tyre load, temperatures and brakes. It is made for a second screen (1920 x 1080) beside your main dash.

![Page 1, Balance, in an oversteer slide on a simulated lap](docs/images/v14-balance.png)

## What it shows

| Page | Answers |
|---|---|
| **Balance** | Is the front or the rear sliding, by how much, and in which part of the corner? Slip angle, balance verdict, g-meter, tyre loads. |
| **Tyres and car** | Are the tyres in their window? Core and tread temperatures, pressure against target, suspension travel, g-g diagram. |
| **Brakes** | Where did I lock up? Braking zones, corner log, disc temperatures, event list. |

Pop-ups for lock-ups, slides, overheating and flags appear over every page.

<table><tr>
<td><img src="docs/images/v14-tyres.png" alt="Page 2, Tyres and car"></td>
<td><img src="docs/images/v14-brakes.png" alt="Page 3, Brakes"></td>
</tr></table>

The pictures are drawn from a simulated lap. **[The dashboard guide](docs/GUIDE.md)** explains every panel, colour and alert, the older versions, and the performance work.

## Status

- **1.4** is the current dash. Its thresholds, colours and flash rates have not been checked while driving, only in SimHub's client and on one held frame of a real session: see `TO_VERIFY.md` section AA.
- **1.0.0** has been driven in Assetto Corsa (Nordschleife, Zandvoort). The Competizione side was built from SimHub's property list and checked offline only.
- Built for **SimHub 9.12.9**. iRacing is not supported yet.

## Install

1. Download this repository, or `TelemetryMasterSuite_v1_4.simhubdash` from [`dash/out/`](dash/out).
2. In SimHub, open Dash Studio and import that file. Older versions can stay installed beside it.
3. Show it on your second screen like any other Dash Studio dashboard.
4. In **Controls and events**, map a wheel button to **Show next dash screen** and another to **Show previous dash screen**.
5. Drive. In Assetto Corsa the slip angle is estimated, so the balance reads `EST`; give it a few seconds of straight road.

`dash/out/TMSProbe.simhubdash` is a separate diagnostic dash that prints raw property values.

## What works in which game

| | ACC | AC |
|---|---|---|
| Slip angle | from SimHub's body-frame velocity | **estimated** from world velocity and heading; it learns the heading convention on straights, so give it a few seconds |
| Balance and grip use | per-tyre slip angles (named in SimHub's catalog, not yet seen live) | from AC's `WheelSlip` (see limits) |
| Sectors | the game's when it gives them | timed by the dash from the sector index (AC lacks sectors 2 and 3) |
| Delta to best | the game's | SimHub's PersistantTracker delta |
| Gaps | ahead and behind in the top bar | not available, the bar shows lap and last lap instead |
| Fuel per lap | SimHub's computed value when it has one | measured by the dash (SimHub's value read 0 in AC) |
| Oil and water temperature | yes | AC reports 0, shown as n/a |

## Known limits

- **AC balance numbers are not real degrees.** AC has no slip angle; the balance meter, the grip use and the last-corner card use `WheelSlip`, which is unitless, multiplied by 180/pi and printed with a degree sign. Which end slides more is right; the size is not in degrees, and the "neutral" band is very tight in those units. The slip angle itself (the big number) is a real angle.
- Corners as light as 0.3 g (a kink at speed) are logged and get a verdict.
- The direction words in the G-force block assume SimHub's lateral g is positive to the left (inferred from the first probe).
- iRacing is not supported (yet).

## Development

### Tests

`npm test` runs the physics tests, the adapter tests, the dash tests (sectors, lap history, G peaks, slip statistics, corner log, ...), and a validator that checks the generated dash against the file format of reference dashboards, checks that every text fits its box, parses every formula as ES5, and **runs all formulas on simulated ACC and AC telemetry** (583 formulas across 788 items on three pages). An identity test checks that the formulas shared with the frozen 1.0.0 library give exactly its output, and that every formula gives the same output however SimHub hosts the library (shuffled order, several JavaScript engines, the kill switch) over a simulated lap (about 30 s). A glance test steps the pop-up, balance, load, suspension and event logic with a mock clock (22 tests). A paging test simulates a page that is hidden for a few seconds and checks that every panel then shows what it would have shown (about 40 s).

### Checking a dash in SimHub's real client

With SimHub running and the dash imported, `node tools/cdp_dash.js TelemetryMasterSuite_v1_4 12` (add `--page 2` to switch to page 2 first) renders it headlessly in SimHub's own web client, prints console errors and uncaught exceptions, compares the number of rendered items with the file and saves a screenshot. SimHub caches a dash definition by file modified time, which once made re-imports look unchanged and blank; the packager now stamps every file with the build time (see `TO_VERIFY.md` section S).

### Build

```
npm install
node build/build_dash.js
node build/build_probe.js
python build/package.py
npm test
```

Python needs Pillow. The pictures of version 1.4 in this file: `python tools/readme_pictures.py` (it runs `build/preview.js` for each moment and scenario, takes the screenshots with headless Edge and cuts and labels them). One picture by hand: `node build/preview.js ac 40`, then open `dash/out/preview_ac.html` (`acc` for Assetto Corsa Competizione, a third argument `practice` for a practice session).

## Repository layout

| Path | What it is |
|---|---|
| `dash/out/*.simhubdash` | the finished packages: the current dash (`TelemetryMasterSuite_v1_4`), the 1.3, 1.2 and 1.1 dashes, the unchanged 1.0.0 dash and the probe |
| `dash/js/tms_dash.js` | the binding library shipped inside the dash |
| `dash/assets/` | images embedded in the dash |
| `lib/` | physics and game adapters, ES5, no SimHub dependency |
| `build/` | generator, probe generator, packager, preview renderer, layout geometry |
| `tools/` | the real-client check, image helpers |
| `test/` | unit tests and the build validator |
| `docs/GUIDE.md`, `docs/images/` | the dashboard guide and its pictures |
| `mock/` | the first HTML mock the layout started from (out of date: the builder now changes the layout itself) and a telemetry simulator |
| `template_extracted/` | an empty 1920 x 1080 dash exported from SimHub, used as the packaging template |
| `TO_VERIFY.md`, `property-map.md` | what was measured and what was only inferred, and the SimHub property names the dash reads |
| `docs/notes/` | the design notes written while the dash was built (historical: the layout is now generated by `build/build_dash.js`) |

Kept local on purpose: third-party reference dashboards, read to learn the file format and which property names exist, never copied (`friend_extracted/`, `ref_extracted/`; the three schema tests skip without them), the raw source images for the car and wheel cut-outs, and one-off patch scripts.

## Release notes

See `CHANGELOG.md`.

## License

MIT, see [LICENSE](LICENSE). The license covers the code and the dash layout. The car and steering-wheel pictures were cut from third-party images and are not covered by it. They are also inside the dash packages, in 1.4 only in the preview picture: see [LICENSE-ASSETS.md](LICENSE-ASSETS.md).

Unofficial. Not affiliated with SimHub, Kunos Simulazioni or MOZA Racing.
