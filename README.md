# OwlDeck

Multi-column X & multimodal web viewer Chrome/Edge extension (No API key required).

## Download
Download the latest `OwlDeck-v*.zip` from [Releases](https://github.com/kaikai0730/xdeck/releases/latest).

## v3.0.1 Highlights
- **Live Chronological Image Grid + Direct Folder Saving**:
  - Incremental diff rendering (zero flicker), sticky status bar (`最新順 · 件数 · 最上段経過時間`), `2列 / 3列` toggle, `NEW` badge, and one-click **folder bookmark icon (`📁`)** directly on every tile.
- **Flexible Layout & 3-Row Vertical Splits**:
  - Stack up to **3 rows per lane** with independent 60fps vertical resize dividers.
  - Intuitive drag & drop: top row drags the whole stack together, lower rows detach cleanly on horizontal drag, board edges auto-scroll during drag, floating drop-zone badges, plus one-click `⇤ 先頭` jump.
  - Per-column header auto-hide toggle (always visible by default), scrollable `⋮` menus on compact rows.
- **Engagement Filters & Live Auto-Intake**:
  - Filter by minimum Likes / Retweets (`min_faves:` / `min_retweets:` in Search + client-side filtering on Lists, Home, Wall, and Grid).
  - Automatic live intake of X's native "Show N new posts" banner across all X columns + faster refresh scheduler (down to 15s).
- **Zero-Reload Preset Switching & Multimodal Polish**:
  - DOM Keep-Alive preset cache for instant switching without reloading iframes.
  - Quick-Add support for **note** (with automatic cross-site cookie sync for login), **OwlNight (`owlnight.jp`)**, **Gemini**, **Google Search**, **YouTube / Shorts**, and **YouTube Music**.
  - Automatic Light Mode adaptation for dark-mode X columns, reload autoplay blocking (videos & music), URL link-card oscillation fix, and dedicated bottom scrollbar clearance.

## v3.0.0 Highlights
- Rebranded from XDeck to **OwlDeck** with full `#xdeck` / auto-updater compatibility.
- Lazy-loaded Notification & DM docks, offscreen/idle column sleep, host-separated YouTube Music dock, and background tab Shorts freeze fix.
