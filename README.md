# OwlDeck

Multi-column X viewer Chrome/Edge extension (No API key required).

## Download
Download the latest `OwlDeck-v*.zip` from [Releases](https://github.com/kaikai0730/xdeck/releases/latest).

## v3.0.0 Highlights
- **Memory Optimization & Column Sleep**:
  - Lazy-loaded Notification & DM docks with automatic idle memory release.
  - One-click header sleep button + automatic offscreen/idle column hibernate & auto-wake on scroll.
  - Scoped `primaryColumn` MutationObserver, cached DOM scans, consolidated frame heartbeats, and background tab video pause.
- **Enhanced Image-Only Columns**:
  - Live chronological 2-column Image Grid (`画像グリッド`) preserving latest order and RTs.
  - High-density **Image Wall (`画像ウォール`)** mode with full-resolution lightbox & original post jump.
- **Workspaces, Wide Bottom Span & Linear-Inspired UI**:
  - Sidebar workspace presets (create, duplicate, switch, rename, delete).
  - Multi-lane bottom wide spanning + one-click column reordering (left / right / vertical swap).
  - Clean non-neon matte dark UI with redesigned column settings drawer.
