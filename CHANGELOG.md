# Changelog

## Unreleased

- **LUNA Builder SDK 3.1.3:** `vendor/luna.global.js` is now the 3.1.3 build (was 3.1.2). The manifest drops the unused `engines` field.
- The manifest now says `"unload_on_close": true`, so closing the window clears the takes on every LUNA version, as the README says (LUNA 3.1.2 kept a closed window running hidden).

## 1.1.0 — 2026-11-30

- **New icon,** clearer about what the Add On does.
- **Solid colours:** the accent colour is now one flat colour, without gradients.
- When LUNA closes the window or quits, the Add On now closes its connection to LUNA and stops, instead of staying behind.
- The guide's buttons no longer spill out of their box in some languages.

## 1.0.1 — 2026-11-26

- **Fixed on Windows:** LUNA on Windows sizes the page to the window's outer size, title bar and frame included, so the bottom 39 px and the right 16 px were hidden. The page now leaves that space out on Windows, so everything at the bottom and right edges shows in full.
- **Report copy:** Alt-click on the version now always says in the status bar that the report was copied. Where the system clipboard is blocked (seen on some Windows set-ups) it uses a fallback, and if that fails too it shows the report selected so you can copy it by hand.

## 1.0.0 — 2026-11-25

- First release: keeps what you play on your MIDI keyboard as takes while the window is open,
  with LUNA playing or stopped, for the last 15 minutes.
- A new take after 5, 10, 20 or 30 seconds of silence, or when the transport starts or stops.
- Takes played with LUNA rolling go back to the bars they were played over; free takes go to the
  cursor with their timing.
- Capture the last one (button or C key), or any take from the list; listen first through the
  track's instrument; armed, selected or new track; one undo step.
- Sustain pedal folded into note lengths (optional); input device and channel filters.
- Input list with a live light per MIDI device and what it is sending, to pick the right one at a glance.
- A short guide the first time it opens, in the language you choose first, and again from the Guide button.
- Drop with a click: drag a take out of the window, then click in the arrangement where it goes.
- Dark and grey themes, seven colours, 7 languages, Alt-click the version for a support report.
