# OwlDeck

Multi-column X & multimodal web viewer Chrome/Edge extension (No API key required).

## Download
Download the latest `OwlDeck-v*.zip` from [Releases](https://github.com/kaikai0730/xdeck/releases/latest).

## v3.1.0 Highlights
- **1-Click List Actions**:
  - Direct **📋＋ Add/Remove List** button right on every tweet action bar (opens X's native List selector in 1 click without opening `⋮`), plus compact narrow-column metric spacing so counts and icons never overlap.
  - Direct **`＋ カラム追加`** button injected onto every row of X's Lists page (`/i/lists`).
- **Floating Compose Popup & Instant `<16ms` Popups**:
  - New **✏️ ポスト作成** popup right beside Notifications & DM in the left rail.
  - Hover iframe pre-warming + removal of heavy `backdrop-filter: blur(22px)` + `90ms` GPU snap transitions eliminate the ~300ms popup open delay.
- **X-First Quick-Add & Cleaner Rail**:
  - Removed the unused top-left brand icon; grouped non-X services (YouTube, YouTube Music, Google Search, Gemini, note, OwlNight) under a clean click-to-toggle **「その他のカラム」** section.
- **Reliable Refresh + Persistent `NEW` Markers**:
  - Pull-to-refresh and Grid `↻ 更新` reliably reload fresh posts across Lists, Search, Home, and Grids while preserving pre-reload seen post IDs in `sessionStorage` so every newly arrived post keeps its **`NEW` badge & `新着 +N`** indicator.
  - Fixed Home auto-refresh / scroll-top accidentally opening X's「並べ替え（人気 / 最新）」dropdown menu; prioritized 60s auto-refresh for **Home (Following)**.
- **Bookmark Video Thumbnails & Auto-Hide Header Polish**:
  - 4-stage video poster extraction + 16:9 fixed-aspect thumbnail cards with clean fallbacks in both Bookmark Popups and Bookmark Folder columns.
  - Auto-hidden column headers now use `pointer-events: none` while collapsed and a `300ms` hide grace delay + focus/menu lock when open so they never fight top buttons or vanish unexpectedly.

## v3.0.2 Highlights
- Video Grid (`動画グリッド`) with 4-stage thumbnail extraction + delayed hydration, bottom-docked grid bar under auto-hidden headers, and persistent `note.com` login via OwlDeck-scoped `declarativeNetRequest` rule `9002`.

## v3.0.1 Highlights
- Live chronological Image Grid, up to 3-row vertical splits, stack-preserving Drag & Drop, engagement filters (`minLikes` / `minRetweets`), zero-reload preset switching (DOM Keep-Alive), Light Mode auto-adaptation, and `note` / `owlnight.jp` columns.

## v3.0.0 Highlights
- Rebranded from XDeck to **OwlDeck** with full `#xdeck` / auto-updater compatibility, offscreen/idle column sleep, host-separated YouTube Music dock, and background tab Shorts freeze fix.
