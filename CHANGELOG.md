# Changelog

## 1.2.0 - 2027-01-02

### Features
- **A compact card**: `show_subtitle: false` and `show_readout: false` leave out the subtitle and the large value, `tiles` chooses the tiles and their order, each on its own, in YAML and in the visual editor. *Estimated activity* and the alerts stay (#42).

## 1.1.0 - 2027-01-01

### Features
- **What the pump's activity is read from**: without a running sensor, the card no longer says *Pumping*. From the power, it says *Estimated activity* and *Electrical activity · last 24 hours*; from the switch alone, *Powered* and *Outlet on*. An outlet left on no longer gives an alert by itself: write `max_run` to have one. The durations and the strip are computed as before, and nothing changes with a running sensor (#40).

## 1.0.14 - 2027-01-01

### Fixes
- **`animations: false`** stops everything that moves in the card: its transitions too, and what still moved outside the illustrated header. Its states and its buttons stay.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.0.13 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.
- When a value changes, the card is updated in place instead of being written again: hover, focus, scroll and animations are kept.

## 1.0.12 - 2026-12-27

### Performance
- The card is no longer written again when an update changes nothing it shows, such as a sensor's last decimals.

## 1.0.11 - 2026-12-26

### Fixes
- The card was drawn again at every update of Home Assistant, several times a second, while the pump runs.
- The dashboard no longer jumps back up when the card is drawn again.

## 1.0.10 - 2026-12-12

### Fixes
- Translations: a card built while its language was still loading — not yet in the page (masonry view, a view kept in cache, a cold start of the iOS app) — is now redrawn in its language once the file is in, instead of staying in English. A language file that fails to load is fetched again after 1, 2, 4, 8 then 16 s, and the language picked in Home Assistant is fetched at once along with the page's.
- The start / stop button follows the charter of the ha-* cards: an outline on a see-through face instead of a filled round, running with an accent outline and icon; the figure tiles take the 10 px radius of the tiles.
- Visual editor: the option labels are translated again once the language's file is in.

## 1.0.9 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel (the dot alone at 226 px, its label at 226.25 px) kept the old placement, the title cut to « S… » beside the label.
- Status pill: a title or a label cut by less than a pixel is now seen — their whole widths are measured from their text (fractional), not from the whole-pixel scroll and client widths.

## 1.0.8 - 2026-12-03

### Fixes
- **Child devices** (Home Assistant 2026.12 splits multi-outlet and multi-channel devices of Matter, ZHA, HomeKit and UniFi into child devices): an entity whose child device has no area of its own takes the area of its parent device in the area filter, so it no longer drops out of its room.

## 1.0.7 - 2026-11-27

### Fixes
- Tiles have the 10 px corner radius shared by the ha-* cards.

## 1.0.6 - 2026-11-24

### Maintenance
- The card source is split into ES modules: `src/shared/` (entry `src/shared/index.js`), `src/water-pump-card/` (entry `src/water-pump-card/index.js`), cut at its sections, with the translations in one file per language (`i18n/<lang>.js`). `scripts/bundle.mjs` concatenates them back, in their original order, into the same single file and per-language files as before; the tests evaluate that bundle.

## 1.0.5 - 2026-11-22

### Performance
- Card picker: the previews are back (`preview: true`), and light. Each card's preview is drawn only once it scrolls into view of Home Assistant's card picker, which otherwise builds the preview of every card at once: until then it holds Home Assistant's state (no render, no history request, no animation). On a dashboard or in the card editor the card is drawn as before.

## 1.0.4 - 2026-11-22

### Performance
- Card picker: the cards no longer ask Home Assistant for a live preview (`preview: false` in `window.customCards`). The picker drew every card at once (history requests, animations), which made the list slow to open; it now shows each card's description instead.

## 1.0.3 - 2026-11-20

### Fixes
- The minute refresh (running for, last run, the 24-hour strip) now also runs in browsers without `ResizeObserver`.
- README: the options table gets a *Card* column (`both` / `mini`), and a Support section.
- Mini card: its size for the masonry view counts the 90px banner (2 rows; 1 with `illustration: false`).

### Performance
- About 420 lines of unused code copied from the room cards (rooms, lights, plugs, toggle mini card, rooms panel and their styles) are gone from the bundle.
- The 19 room-card strings left in the shared translations (rooms, layout, columns, thresholds, sort…) are gone in every language; the editor labels and helpers this card uses are unchanged (checked in every language), and a test keeps unused shared keys out.

### Maintenance
- The commitlint config loads as an ES module: the `commit-msg` hook failed on every commit.
- Tests: the discovery on varied devices (a Tuya plug with French names and a diagnostic power sensor, an ESPHome controller with an unavailable running sensor, psi and m³/h, hidden and foreign entities).

## 1.0.2 - 2026-11-18

### Maintenance

- **README**: the supported integrations' logos (Shelly, ESPHome, ZHA, TP-Link, Tuya, Tasmota, Modbus) under the card's own logo and in the *Supported integrations* table.

## 1.0.1 - 2026-11-18

### Fixes
- Illustrated header: `auto` now follows the Home Assistant theme alone — a light theme keeps the day picture after sunset, a dark theme still shows the night one.

## 1.0.0 - 2026-11-17

### Features
- **Water pump card** (`custom:water-pump-card`): a pump read from its switch, its running sensor or its power (`threshold`) — pumping, idle, alert, offline — with *Pumping for 38 s* or *Last run 12 min ago*.
- **Level gauge** of the pit or tank (a level sensor in %, `level`) with its start, stop and alarm marks (`level_start`, `level_stop`, `level_alarm`, 85 % for a sump pump by default).
- **Three tiles**: pressure and flow when reported, today's cycles, their average, the volume pumped or the runtime, the power. **Runs of the last 24 hours** as bars on a day-long strip (`show_runs`).
- **Alerts**: the alarm sensor (`alarm`, a high-level float or a fault), a level at or above its alarm mark, a run longer than `max_run` minutes (10 for a sump pump, 30 for a water pump). The pump's **switch** as a round button (`show_controls`).
- **Illustrated header**: a 90 px banner with the pump in its place — a sump pump in its pit with the water at its level and the alarm line, a water pump between its well and the tap with its pressure gauge, an industrial pump and its motor on a skid — water running and fan turning while it pumps; the badge's icon in the state's colour and the status pill placed by measurement; kinds found from the name in 22 languages or set with `kind`; night mode (`illustration_theme`); `illustration: false` for the classic header.
- **Water pump mini card** (`custom:water-pump-mini-card`): the banner with the state, the alerts, the level and the run as chips, and a zoom to the full card.
- Visual editor for every option; labels in 22 languages, English in the bundle and the others loaded on demand.
