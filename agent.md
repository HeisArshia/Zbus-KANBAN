# ZBUS PROJECT KANBAN & PRE-LAUNCH CHECKLIST (`agent.md`)

You are building a **mobile-first, bilingual (Persian RTL + English LTR) Kanban & Pre-Launch Checklist web app** for managing the **ZBUS (زی‌بس)** university bus tracking project. The user will host this app on a static GitHub Pages repo and use it primarily on their **phone** to track tasks, move cards across customizable columns/fields, and plan updates.

---

## Hard Limits & Tech Stack (Must Follow)
- **No React, no Node, no npm, no build tools, no backend, no database.**
- **Single-file or ultra-light static setup:** Output a complete, self-contained `index.html` (plus optional `manifest.json`) that runs directly when opened in a mobile browser or deployed on GitHub Pages.
- **Allowed CDNs only:**
  - Tailwind CSS: `<script src="https://cdn.tailwindcss.com"></script>`
  - Vazirmatn Font: `https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css`
  - SortableJS (for smooth touch drag-and-drop on mobile & desktop): `https://cdn.jsdelivr.net/npm/sortablejs@1.15.2/Sortable.min.js`
- **Persistence:** Save all board state (columns/fields, cards, checklists, notes, priorities) automatically in `localStorage` (`zbus_pm_board_v1`), PLUS provide **Export JSON / Copy Backup** and **Import JSON** buttons so the user never loses data across devices or browsers.
- **Step-by-step execution rule:**
  - Work **ONE small step at a time**.
  - Output the **COMPLETE, ready-to-copy code** for every file created or modified in that step (never use `...` placeholders).
  - After every step, give clear mobile/browser testing instructions and **STOP immediately to wait for `"next"`**.

---

## Core Product Requirements & UI/UX Spec

### 1. Bilingual Support (Persian RTL + English LTR)
- Support smooth bilingual usage:
  - Cards and column titles can contain **both Persian and English** seamlessly (`dir="auto"` on card titles, descriptions, and inputs so Persian aligns RTL and English aligns LTR naturally).
  - Include a quick **UI Language Toggle (`FA / EN`)** in the header that switches app chrome labels (buttons, filters, modals) between Persian (`dir="rtl"`) and English (`dir="ltr"`), while preserving user-written card/column text as-is.

### 2. Customizable Columns / Fields (Kanban + Checklist Hybrid)
- **Default Columns (Fields):**
  1. `Phase 1: Pre-Launch Must-Haves | پیش از انتشار` (Critical fixes before real campus launch)
  2. `Phase 2: UX & Map Polish | بهبود نقشه و تجربه کاربری` (High-value passenger & editor upgrades)
  3. `Phase 3: Scale & Future | توسعه و مقیاس` (Multi-driver, schedules, optimizations)
  4. `Done ✅ | انجام شده` (Completed tasks)
- **Full Field / Column Management:**
  - **Edit Column Name:** Tap any column header title (or its pencil icon) to rename it inline or via modal, and pick a column accent color.
  - **Add New Column / Field:** Button (`+ Add Field / افزودن ستون`) to create new columns anytime (e.g., `In Progress`, `Testing on Bus`, `Bugs`).
  - **Delete / Reorder Columns:** Allow moving columns left/right and deleting empty/unwanted columns (with confirmation if it has cards).

### 3. Cards & Touch Drag-and-Drop Between Fields
- **Add Card to Any Field:** Every column has a prominent `+ Add Card` button at the top/bottom to create a new task card directly in that field.
- **Card Details (Tap card to open clean bottom sheet):**
  - Title (`dir="auto"`)
  - Detailed notes / technical implementation steps (`dir="auto"`)
  - Priority badge (`High / فوری` red, `Medium / متوسط` amber, `Low / عادی` slate)
  - Target file tag (`index.html`, `driver.html`, `editor.html`, `data.js`, `api.php`, `Infra`)
  - Sub-checklist items inside a card (add/toggle/delete sub-tasks)
  - Quick **"Move to Field"** dropdown inside the card modal (as a fast 1-tap alternative to dragging on small screens)
  - Delete card button
- **Smooth Drag-and-Drop (Mobile Touch + Desktop Mouse):**
  - Use **SortableJS** (`group: 'zbus-fields'`, `delay: 150`, `delayOnTouchOnly: true`, `animation: 180`, `ghostClass`, `dragClass`) so long-pressing a card on a phone lets the user drag and drop it smoothly into another column/field, auto-scrolling horizontally across columns if needed.
  - Persist the new column and card order to `localStorage` immediately on `onEnd`.

### 4. Premium Mobile-First UI/UX
- **Brand Palette:** Deep Campus Green (`#0f3b1f`) header accent, clean soft slate canvas (`#f1f5f9`), crisp white elevated cards (`rounded-2xl`, subtle borders and shadows), clear visual progress bar in the header showing `X / Y Tasks Completed` (`%`).
- **Mobile Board Navigation:**
  - Horizontal snap-scrolling Kanban board on mobile (`overflow-x-auto snap-x`), where each column is ~`85vw` wide (max `360px`) so the edge of the next column peeks out, inviting horizontal swipe/drag.
  - Quick column jump pills below the header so the user can tap any field name to scroll straight to it.
  - Search & filter bar (filter by text, priority, or target file like `api.php` / `index.html`).
  - Optional **Dark Mode toggle** for comfortable night planning.

---

## Pre-Loaded Initial Dataset (`DEFAULT_BOARD`)
Pre-populate the first-time board with these real, prioritized **ZBUS (زی‌بس)** tasks (with a `"Reset to Default ZBUS Roadmap"` option in settings):

### Field 1: `Pre-Launch Must-Haves | پیش از انتشار`
1. **Fix typos in `data.js` & duplicate script in `driver.html`** — `[High]` `[data.js / driver.html]`
   - Fix `"پارکنیگ"` → `"پارکینگ"` and `"ایانمنش"` → `"ایرانمنش"`. Remove duplicate trailing `apiInfo` snippet at bottom of `driver.html`.
2. **Harden `api.php` PIN, CORS & rate limit** — `[High]` `[api.php]`
   - Change `DRIVER_PIN` from `1234` (support Render env var), restrict `Access-Control-Allow-Origin` to GitHub Pages URL, and rate-limit wrong PIN attempts.
3. **Render free-tier cold-start UX + cron keep-alive** — `[High]` `[index.html / Infra]`
   - Show `"سرور در حال بیدار شدن است (۳۰–۶۰ ثانیه)..."` when initial API fetch takes >3s, and set up free external cron ping during campus hours (`07:00–20:00`).
4. **Hide public `ویرایشگر` link on student map** — `[Medium]` `[index.html]`
   - Remove visible editor button from header; open `editor.html` via direct URL or 5-tap secret gesture on ZBUS logo.
5. **Add confirmation before driver ends trip (`پایان سفر`)** — `[High]` `[driver.html]`
   - Prevent accidental trip termination on bumpy roads with a confirm prompt/sheet.

### Field 2: `UX & Map Polish | بهبود نقشه و تجربه`
6. **Interactive tap-on-map picker in `editor.html`** — `[High]` `[editor.html]`
   - Embed Leaflet map in `editor.html` so admins tap to set stop/place coordinates and draw route polylines instead of typing `lat, lng` manually, plus pre-download validation warnings.
7. **Passenger "Locate Me" & nearest stop button** — `[Medium]` `[index.html]`
   - Add `"مکان من"` button showing student GPS dot and walking distance/time to nearest stop.
8. **Route name badges, bus direction arrow & tabular ETA digits** — `[Medium]` `[index.html]`
   - Display route labels on map lines, heading arrows on bus pins, and `font-variant-numeric: tabular-nums` so countdown numbers don't jitter.
9. **RTL arrow & copy consistency + system freshness check** — `[Low]` `[index.html / driver.html]`
   - Standardize `"ایستگاه"` / `"در حال رسیدن"`, verify RTL arrows (`←`), and ensure timestamps are clear.
10. **Service Worker (`sw.js`) for instant app-shell loading** — `[Medium]` `[Infra]`
    - Cache HTML/logo/manifest for fast opens on weak campus mobile data with an offline banner.

### Field 3: `Scale & Future | توسعه و آینده`
11. **Split large inline scripts into modular `.js` files** — `[Medium]` `[index.html]`
    - Separate `live.js`, `planner.js`, and `map.js` as features grow while staying zero-build.
12. **Per-driver PINs & driver identification** — `[Medium]` `[api.php / driver.html]`
    - Map individual PINs to driver names in `api.php` so access can be revoked per driver.
13. **Bus frequency / timetable fallback (`هر ۱۵ دقیقه`)** — `[Low]` `[data.js / index.html]`
    - Show expected headway when no live driver is online.
14. **Dark mode for passenger & night theme for driver** — `[Low]` `[index.html / driver.html]`
    - Toggleable dark UI + dark map tiles for night rides.
15. **Pre-compile static `tailwind.css` before full campus launch** — `[Low]` `[Infra]`
    - Replace runtime Tailwind CDN script with a tiny static CSS file once UI stabilizes.

### Field 4: `Done ✅ | انجام شده`
16. **Core map, Voyager tiles, splash screen & PWA manifest** — `[index.html / manifest.json]`
17. **Live PHP relay (`api.php`) with `flock()` & `serverTime` sync** — `[api.php]`
18. **Driver GPS panel with Wake Lock & throttled sync** — `[driver.html]`
19. **Moovit-style Trip Planner with walk/ride/transfer legs** — `[index.html]`

---

## Implementation Steps (Execute ONE Step at a Time)

- **Step 1: App Shell, Bilingual Header, Progress Bar & Board Layout (`index.html`)**
  Build the complete responsive shell with `#0f3b1f` header, overall progress bar, `FA/EN` language toggle, search/file filter bar, horizontal snap-scrolling Kanban columns, column jump pills, and `localStorage` initialization with `DEFAULT_BOARD`.
- **Step 2: Editable Column/Field Headers, Add/Delete/Reorder Fields & Card Rendering (`index.html`)**
  Add inline/modal editing for column names and colors, `+ Add Field`, column reordering/deletion, and rich task cards (priority color bar, `dir="auto"` title, file badge, sub-checklist progress, and `+ Add Card` button per field).
- **Step 3: Touch Drag-and-Drop Between Fields (SortableJS) (`index.html`)**
  Integrate SortableJS across all columns so cards can be smoothly dragged and dropped between fields on both phone touchscreens and desktop, updating `localStorage` and progress stats automatically.
- **Step 4: Card Detail & Edit Bottom Sheet + Sub-Checklists (`index.html`)**
  Build the mobile bottom-sheet modal to create/edit a card's title, notes, priority, target file, quick "Move to Field" selector, and interactive sub-checklist items.
- **Step 5: JSON Backup Export/Import, Dark Mode & PWA Polish (`index.html` + `manifest.json`)**
  Add Export/Copy/Import JSON backup modal, Reset-to-Default option, optional Dark Mode toggle, and `manifest.json` so the user can install the Project Manager onto their phone's home screen.

---

Start with **Step 1** only. Output the complete, ready-to-copy `index.html` file and mobile/browser testing instructions, then stop and wait for `"next"`.
