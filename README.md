# OwlDeck

Multi-column X & multimodal web viewer Chrome/Edge extension (No API key required).

## Download
Download the latest `OwlDeck-v*.zip` from [Releases](https://github.com/kaikai0730/xdeck/releases/latest).

## v3.0.2 Highlights
- **Video Grid (`動画グリッド`)**:
  - Chronological 2/3-column grid for video & GIF posts (auto-applies `filter:videos` on Search, preserves RTs on Lists), with 4-stage thumbnail extraction + delayed hydration, play/duration/`GIF` badges, direct folder bookmark button (`📁`), and fullscreen video lightbox playback without autoplay overhead.
- **Reliable Refresh Across Lists, Search & Grids**:
  - Grid `↻ 更新`, Left-Rail "Refresh All", and timer auto-refresh now automatically fall back to a real frame reload whenever X has no in-place refresh control (Lists, Search, Profiles).
- **Persistent `note` Login**:
  - Dedicated OwlDeck-tab `declarativeNetRequest` session rule (`9002`) + `chrome.cookies` sync keeps `note.com` logged in cleanly across refreshes without third-party `SameSite=Lax` logout races.
- **Auto-Hidden Header + Grid Bar Collision Fix**:
  - Automatically docks the Image/Video Grid status bar at the bottom whenever per-column header auto-hide is enabled, and narrows the top hover trigger strip to `8px`.

## v3.0.1 Highlights
- Live chronological Image Grid with incremental diff rendering, `2列 / 3列` toggle, elapsed time, and direct tile `📁` folder saving.
- Up to **3-row vertical splits** with 60fps resize dividers, intuitive drag & drop (top moves stack, lower rows detach individually, board edge auto-scroll, `⇤ 先頭` jump), per-column header auto-hide, and scrollable `⋮` menus.
- Engagement filters (`minLikes` / `minRetweets`), live auto-intake of X's new-posts banner, zero-reload preset switching (DOM Keep-Alive cache), `note` & `owlnight.jp` quick-add, automatic Light Mode adaptation for dark X, reload autoplay blocking, and URL link-card oscillation fix.

## v3.0.0 Highlights
- Rebranded from XDeck to **OwlDeck** with full `#xdeck` / auto-updater compatibility, offscreen/idle column sleep, host-separated YouTube Music dock, and background tab Shorts freeze fix.
