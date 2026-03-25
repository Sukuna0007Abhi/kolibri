# Experimental Foliate EPUB PoC

This PoC adds an **experimental foliate renderer path** in the existing EPUB viewer while preserving `epubjs` as default.

## What changed

- Default behavior remains `epubjs`.
- A query toggle enables foliate mode:
  - `?epubEngine=foliate`
- Foliate mode uses the `<foliate-view>` web component and:
  - opens EPUB from the same `defaultFile.storage_url`
  - supports next/previous navigation
  - listens to `relocate` event for progress updates
  - persists location into content state in PoC format
- Search and settings sidebars are intentionally disabled in foliate mode for stability.

## Demo flow (for recording)

1. Open EPUB normally (default `epubjs`) and show baseline behavior.
2. Add `?epubEngine=foliate` to URL and reload.
3. Show badge: `Experimental foliate mode`.
4. Show:
   - book loads
   - next/previous works
   - progress slider updates
5. Mention known gaps in caption:
   - TOC/search/settings parity not implemented yet
   - location mapping uses PoC format, not EPUB CFI parity yet

## Quick parity checklist

- [x] EPUB opens
- [x] Next page
- [x] Previous page
- [x] Progress emits on relocate
- [ ] TOC parity
- [ ] Search parity
- [ ] Theme and text-size parity
- [ ] Saved location format parity with epubjs CFI

## Notes for proposal

This PoC is meant to validate **integration feasibility** and reduce risk before full migration. It intentionally keeps scope small and makes incomplete areas explicit.
