# EPUB Foliate PoC Demo Script (3-5 min)

Use this script to record a mentor-ready proof-of-work demo.

## 0) Pre-flight

- Ensure backend is running: `py -3.12 -m kolibri status`
- Open: `http://127.0.0.1:8000/`
- Log in and navigate to any EPUB content item.

## 1) Baseline (default engine)

1. Open EPUB with normal URL (no `epubEngine` query param).
2. Say: "This is current baseline behavior using epubjs."
3. Show one page navigation action.

## 2) Switch to foliate mode

1. Add query param to the same URL:
   - `?epubEngine=foliate`
   - If URL already has params, append `&epubEngine=foliate`
2. Reload.
3. Point to the UI badge: **Experimental foliate mode**.

## 3) Show working PoC behavior

1. Confirm book loads.
2. Click next, then previous.
3. Move progress slider and mention relocate/progress updates are wired.
4. Optional: refresh once to show location is still emitted/saved through current PoC path.

## 4) Call out known gaps (important)

Say clearly:

- "This PoC is integration-first, not full parity."
- "Search/settings/TOC parity are intentionally deferred."
- "Location mapping is PoC format and needs epubjs CFI parity work in the full project."

## 5) Suggested closing (20-30s)

"This validates that a foliate-based renderer can be integrated behind a safe feature toggle while keeping epubjs as default. Next steps are parity milestones, regression tests, and migration of saved-location compatibility."

## Quick Troubleshooting

- If server fails to start:
  - `py -3.12 -m kolibri stop`
  - `py -3.12 -m kolibri start --debug --foreground --port=8000 --settings=kolibri.deployment.default.settings.dev`
- If port is stuck, stop the owning process and restart.
