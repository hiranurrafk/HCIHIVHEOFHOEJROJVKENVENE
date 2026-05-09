# ForkSight -- Detailed Codebase Analysis

> Comprehensive file-by-file analysis of the ForkSight Chrome Extension (v1.6)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture Diagram](#architecture-diagram)
3. [File-by-File Analysis](#file-by-file-analysis)
   - [manifest.json](#manifestjson)
   - [background.js](#backgroundjs)
   - [inject.js](#injectjs)
   - [content.js](#contentjs)
   - [popup.html](#popuphtml)
   - [popup.js](#popupjs)
   - [style.css](#stylecss)
   - [icon.png](#iconpng)
4. [Data Flow](#data-flow)
5. [Feature Inventory](#feature-inventory)
6. [Security Considerations](#security-considerations)
7. [Potential Improvements](#potential-improvements)

---

## Project Overview

**ForkSight** is a Chrome Extension (Manifest V3) that provides real-time Stockfish-powered chess analysis on Chess.com. It overlays colored arrows on the board showing the best moves, supports auto-play, a coach mode, anti-ban mechanisms, and more. The extension communicates with a remote backend at `https://forksight.mertcanyigit.com` for engine analysis.

| Attribute          | Value                                  |
|--------------------|----------------------------------------|
| Manifest Version   | 3                                      |
| Extension Version  | 1.6                                    |
| Target Site        | chess.com                              |
| Engine             | Stockfish (server-side)                |
| Languages          | English, Turkish, German               |
| Auth Model         | JWT (access + refresh tokens)          |
| Monetization       | Freemium (Premium from $2.99/mo)       |

---

## Architecture Diagram

```
+------------------+       +-------------------+       +---------------------+
|   Chess.com      |       |  Chrome Extension |       |  ForkSight Backend  |
|   (Web Page)     |       |                   |       |  (Remote Server)    |
|                  |       |                   |       |                     |
|  wc-chess-board  |<----->|  content.js       |<----->|  background.js      |
|  (board element) |  DOM  |  (ISOLATED world) | msgs  |  (service worker)   |
|                  |       |                   |       |                     |
|  inject.js       |       |  popup.html/js    |       |  /analyze           |
|  (MAIN world)    |       |  (browser action) |       |  /login, /register  |
|                  |       |                   |       |  /refresh, /reset   |
|  Event listeners |       |  style.css        |       |  /stats, /version   |
|  patched for     |       |  (board overlay)  |       |  /notifications     |
|  isTrusted       |       |                   |       |  /ws (WebSocket)    |
+------------------+       +-------------------+       +---------------------+
```

---

## File-by-File Analysis

### manifest.json

**Purpose:** Chrome Extension manifest -- defines metadata, permissions, content scripts, and extension structure.

**Key Configuration:**

| Field                  | Detail                                                              |
|------------------------|---------------------------------------------------------------------|
| `manifest_version`     | 3 (latest Chrome extension standard)                                |
| `permissions`          | `storage`, `notifications`, `alarms`                                |
| `host_permissions`     | `https://*/*` (broad -- allows requests to any HTTPS host)          |
| `content_scripts[0]`   | `inject.js` -- runs in `MAIN` world at `document_start`            |
| `content_scripts[1]`   | `content.js` + `style.css` -- runs in `ISOLATED` world at `document_idle` |
| `action`               | `popup.html` as default popup                                       |
| `web_accessible_resources` | `icon.png` accessible from chess.com pages                     |

**Notable Design Decisions:**
- Two separate content scripts with different world contexts (`MAIN` vs default isolated)
- `inject.js` runs at `document_start` in `MAIN` world to patch native event listeners before Chess.com loads
- `content.js` runs at `document_idle` to ensure DOM is ready

**Potential Issues:**
- `host_permissions: ["https://*/*"]` is overly broad; could be scoped to `https://www.chess.com/*` and the API domain only
- No Content Security Policy (CSP) defined in manifest

---

### background.js

**Purpose:** Service worker that acts as a proxy between the content script and the ForkSight backend server. Handles authentication, API calls, and notification polling.

**Size:** 375 lines

**Key Sections:**

#### 1. Configuration & State (Lines 1-21)
- Default API base URL: `https://forksight.mertcanyigit.com`
- JWT tokens stored in memory (`authToken`, `refreshToken`) and persisted to `chrome.storage.local`
- Restores tokens and API base from storage on startup

#### 2. Notification Polling System (Lines 23-145)
- Uses `chrome.alarms` API with 3-minute polling interval (`NOTIF_ALARM`)
- Generates unique `viewerId` per installation for notification tracking
- Fetches notifications from `/notifications?since={timestamp}` endpoint
- Creates browser notifications with `chrome.notifications.create()`
- Tracks notification events (shown/clicked) via `/notification-event` endpoint
- Handles notification click to open URLs and cleanup metadata

#### 3. Token Refresh Mechanism (Lines 153-188)
- Schedules refresh every 90 minutes (access token valid for 2 hours)
- Sends refresh token to `/refresh` endpoint
- On failure, clears all auth state (tokens removed from storage)

#### 4. Message Handler (Lines 190-374)
Handles messages from content script and popup via `chrome.runtime.onMessage`:

| Message Type      | Action                                              |
|-------------------|-----------------------------------------------------|
| `update_api_base` | Updates API URL (HTTPS only validation)             |
| `get_api_base`    | Returns current API URL                             |
| `verify_token`    | Validates token via `/refresh`, returns user info   |
| `analyze`         | POST to `/analyze` with FEN, depth, multipv         |
| `reset`           | POST to `/reset` to reset engine state              |
| `login`           | POST to `/login` with username/password             |
| `register`        | POST to `/register` with username/password          |
| `logout`          | Clears all auth state locally                       |
| `ping`            | GET to `/` for connectivity check                   |
| `version`         | GET to `/version` for version info                  |
| `game_result`     | POST to `/game-result` with game outcome data       |

**All message handlers return `true`** to indicate async `sendResponse` usage.

**Error Handling:**
- HTTP 429 (rate limit), 503 (server busy), 401 (expired) have specific error messages
- Network errors caught and forwarded as `{ ok: false, error: message }`

---

### inject.js

**Purpose:** Patches `EventTarget.prototype.addEventListener` in the MAIN world to bypass Chess.com's `isTrusted` event validation, enabling programmatic move execution.

**Size:** 58 lines

**How It Works:**
1. Saves original `addEventListener` reference
2. Defines a set of patched event types (mouse, pointer, touch, click, drag events)
3. Overrides `addEventListener` for chess board elements (`wc-chess-board`, `.board`)
4. When a non-trusted event is received, wraps it in a `Proxy` that returns `true` for `isTrusted`
5. Functions on the proxy are bound to the original target to maintain correct `this` context

**Target Elements:**
- `WC-CHESS-BOARD` (custom element tag)
- Elements with `.board` class
- Elements inside `wc-chess-board` (via `closest()`)

**Security Implication:** This is the core mechanism that allows the extension to simulate real mouse events for auto-play functionality. Without this patch, Chess.com would reject programmatic moves.

---

### content.js

**Purpose:** The main content script -- handles all UI, board reading, analysis logic, auto-play, coach mode, and user interaction. This is the largest and most complex file.

**Size:** 3,981 lines

**Major Sections:**

#### 1. Stealth & Cleanup (Lines 1-34)
- Generates random DOM IDs (`_rid()`) to prevent fingerprinting
- Cleans up previous instances on extension reload
- Stores IDs on `window` for cleanup reference

#### 2. Internationalization (Lines 41-471)
- Three complete language packs: English, Turkish, German
- ~100 translation keys per language covering all UI text
- `_detectLang()` auto-detects from `navigator.language`
- Template string support with `{0}`, `{1}` placeholders

#### 3. Configuration Constants (Lines 473-494)
- SVG namespace and viewport (800x800, 100px per square)
- Arrow colors: green, blue, yellow, red, purple (for moves ranked 1-5)
- Arrow widths: 14, 11, 9, 7, 6 pixels
- Highlight colors with decreasing opacity

#### 4. State Management (Lines 496-541)
Key state variables:

| Variable              | Type    | Purpose                                    |
|-----------------------|---------|--------------------------------------------|
| `boardEl`             | Element | Reference to `wc-chess-board`              |
| `svgOverlay`          | SVG     | Arrow overlay element                      |
| `panelEl`             | Element | Main UI panel                              |
| `isAnalyzing`         | Boolean | Lock to prevent concurrent analyses        |
| `autoMode`            | Boolean | Auto-analysis on board change              |
| `autoPlayEnabled`     | Boolean | Auto-play best moves                       |
| `antiBanEnabled`      | Boolean | Anti-detection system active               |
| `autoMatchEnabled`    | Boolean | Auto-queue for new games                   |
| `stealthMode`         | Boolean | Hide all UI (F4 toggle)                    |
| `coachMode`           | Boolean | Coach mode active                          |
| `throwThisGame`       | Boolean | Deliberately lose (anti-ban)               |
| `winStreak`           | Number  | Consecutive wins counter                   |
| `settings.depth`      | Number  | Engine search depth (default 18)           |
| `settings.multipv`    | Number  | Number of principal variations (default 3) |
| `settings.eloCeiling` | Number  | Elo cap for move strength (0=off)          |

#### 5. Opening Book (Lines 543-681)
- Hardcoded opening book with 16 positions and weighted move candidates
- Covers common openings: Sicilian, French, Caro-Kann, Queen's Gambit, English, Reti
- Weighted random selection (`getBookMove()`) for natural-looking opening play
- Used in anti-ban mode for the first 6 moves

#### 6. Panel Styles (Lines 682-754)
- Complete CSS embedded as a string for Shadow DOM injection
- Includes coach mode styles, animations (`taktik-shake`, `taktik-pulse`)
- Toggle switches, eval bar, feedback panels

#### 7. Premium Popup (Lines 756-820)
- Modal overlay promoting Premium features
- Links to GitHub Sponsors for payment
- Features listed: unlimited depth, 5 PV, auto-analysis, auto-play, anti-ban, auto-match

#### 8. Authentication System (Lines 822-1117)
- `showLoginModal()`: Auto-login with stored token, fallback to login UI
- `showLoginModalUI()`: Full login form with username/password
- `showRegisterForm()`: Registration with validation (min 3 char username, min 6 char password)
- `onAuthComplete()`: Post-auth initialization (panel creation, WebSocket, version check, game watcher)
- Guest mode: depth capped at 8, 1 PV, no auto features

#### 9. WebSocket Connection (Lines 1119-1179)
- Converts HTTP URL to WS URL (`https://` -> `wss://`)
- Real-time analysis with progress updates (`depth N...`)
- 30-second timeout on WS analysis
- Falls back to HTTP if WS unavailable

#### 10. FEN Generation (Lines 1260-1406)
- `readBoardFEN()`: Reads piece positions from CSS classes (e.g., `.piece.square-51` with class `wk` = white king on e1)
- `detectCastlingRights()`: Checks both piece positions AND move history for accuracy
  - Reads figurine notation from `<span class="icon-font-chess">` elements
  - Falls back to algebraic notation parsing
- `detectRealTurn()`: Uses highlight analysis + move count to determine whose turn it is

#### 11. SVG Overlay & Arrow Drawing (Lines 1470-1588)
- Creates SVG overlay on top of chess board
- `drawArrow()`: Lines with triangular arrowheads
- `drawSquareHighlight()`: Colored squares for move source/target
- `renderMoves()`: Combines arrows + highlights + score labels
- Respects board flip state

#### 12. Server Communication -- `analyzePosition()` (Lines 1590-1807)
- Dynamic depth adjustment based on remaining clock time:
  - <5s remaining -> depth 3
  - <10s -> depth 5
  - <300s -> depth 15
- Elo ceiling depth mapping: 800->3, 1500->9, 2000->13, 2800->20
- Dynamic server timeout based on clock
- WebSocket-first with HTTP fallback
- Timeout recovery: 3 consecutive timeouts trigger engine reset
- Auto-play logic with opening book integration

#### 13. UI Panel Creation (Lines 1809-2301)
- Uses **Shadow DOM** (`mode: "closed"`) to hide panel from Chess.com's DOM queries
- Draggable panel with full feature controls
- Mode tabs: Full mode vs Coach mode
- All premium features show popup when non-premium users try to activate
- Language switching recreates entire panel to apply translations
- State preservation across language changes

#### 14. Coach Mode (Lines 2441-2833)
- `MutationObserver` watches board for changes
- Analyzes position after each move with 600ms debounce
- Evaluates player's last move quality:
  - >= +0.2: "Excellent move!" (gold)
  - >= -0.3: "Good move" (green)
  - >= -1.0: "Not bad" (yellow)
  - >= -2.0: "Inaccuracy" (red) -- shows missed move
  - < -2.0: "Blunder!" (dark red with shake animation) -- shows missed move
- Tactic detection: gap > 1.5 between best and second-best move
- Hint system: 5 hints per game, shows best move arrow for 5 seconds
- Eval bar with color-coded position assessment

#### 15. Keyboard Shortcuts (Lines 2835-2862)
- `F2`: Analyze position
- `F3`: Clear arrows
- `F4`: Toggle stealth mode (hide/show all UI)

#### 16. Anti-Ban System (Lines 2864-3108)
Sophisticated human-simulation system:

**Clock Analysis (`getClockInfo`):**
- Reads clock elements from DOM
- Determines game time control (bullet/blitz/rapid)
- Position-based clock assignment (top=opponent, bottom=player)

**Delay Calculation:**
- Gaussian random distribution (Box-Muller transform)
- Time-control-based base delays:
  - Rapid (10m+): 5-11s center
  - Blitz (5m): 3-8s center
  - Blitz (3m): 1.5-5s center
  - Bullet: 0.6-2.4s center
- Time pressure factor (0.15x when <10s remaining)
- Thinking spikes every 6-12 moves (2.2x delay)
- Premove simulation (12% chance on simple moves: 150-450ms)

**Move Selection:**
- Phase-dependent accuracy:
  - Opening (moves 1-6): 20% suboptimal, 5% third-best
  - Middle game (7-20): 25% suboptimal, 8% third-best
  - Late middle (21-35): 18% suboptimal, 5% third-best
  - Endgame (35+): 10% suboptimal, 2% third-best
- Critical position detection: forces best move when gap > 2.0
- Elo ceiling: adjusts error rate based on target rating
- Periodic human errors every 8-15 moves
- Score-proximity weighting (similar scores = more likely to pick non-best)

#### 17. Throw Game System (Lines 3110-3165)
- Triggers after 3-6 consecutive wins
- Normal play until move 8-16, then deliberate blunder
- 40% chance of suboptimal moves near blunder point
- 50% chance of continuing to play badly after the blunder

#### 18. Game Result Detection (Lines 3167-3214)
Three-tier detection:
1. `game-over-modal-title-component` -- direct DOM element
2. Score notation (1-0, 0-1, 1/2-1/2) -- language-independent
3. Full page text scan for "Game Review" / "Oyun Incelemesi"

#### 19. Auto-Play Move Execution (Lines 3737-3884)
- **Bezier curve mouse simulation** for human-like movement:
  - 12-21 steps per move
  - Random curve control point perpendicular to direct path
  - Sigmoid easing (slow start -> fast middle -> slow end)
  - Micro-jitter (+-1.5px) simulating hand tremor
  - 8-18ms between steps
- Full event chain: pointerdown -> pointermove... -> pointerup
- Pawn promotion handling with click on promotion piece

#### 20. Auto Match System (Lines 3431-3735)
- Configurable duration (10min to unlimited)
- Game end detection via multiple DOM strategies
- "New Game" tab finding with 7+ selectors and text-based fallback
- Start button finding with 6+ selectors
- `forceClick()`: 5 different click methods including React fiber traversal
- 12 retry attempts with 2s intervals

#### 21. Initialization (Lines 3959-3980)
- Looks for `wc-chess-board` element
- If not found (SPA navigation), uses MutationObserver to wait
- 30-second timeout on observer
- Random 1-3s init delay for anti-fingerprinting

---

### popup.html

**Purpose:** Extension popup UI showing server status, settings, and shortcuts.

**Size:** 237 lines

**Structure:**
- Dark theme (`#1e1e1e` background) matching the panel style
- Server URL configuration input
- Stats grid (3-column: Load, Analyses, Users)
- Keyboard shortcuts reference
- Language selector (Turkish/English)
- Admin panel link (conditionally shown)
- Version info footer

**Notable:** All styles are inline in `<style>` tag (no external CSS for popup).

---

### popup.js

**Purpose:** Controls the popup UI behavior -- server health check, URL management, stats display, version check, and language switching.

**Size:** 183 lines

**Key Functions:**

| Function        | Purpose                                                |
|-----------------|--------------------------------------------------------|
| `detectLang()`  | Auto-detect language from `navigator.language`         |
| `applyLang()`   | Update all UI text elements for current language       |
| `checkServer()` | GET `/stats` to verify server connectivity             |
| `showStats(d)`  | Display load%, total analyses, user count              |
| `checkVersion()`| GET `/version` for server version + admin check        |

**Language System:** Separate i18n implementation from content.js (only TR/EN, no German).

**Admin Detection:** Checks `taktik_is_admin` in storage to show admin panel link.

---

### style.css

**Purpose:** Styles for the analysis panel overlay on Chess.com pages.

**Size:** 247 lines

**Note:** This CSS is loaded via content script but is largely **redundant** -- the content.js injects its own complete CSS via `PANEL_STYLES` string into Shadow DOM. This file defines styles for `#taktik-panel` which is no longer the panel's ID (random IDs are used instead for stealth).

**Key Styles:**
- Fixed position panel (top-right, 280px wide)
- Green accent color (`#2d8a4e`) throughout
- Toggle switch components
- Monospace FEN display
- Status indicators (info/working/success/error)
- Move list with colored borders
- Custom scrollbar styling
- Square highlight transitions

---

### icon.png

**Purpose:** Extension icon (128x128) used in manifest, popup, and about modal.

---

## Data Flow

### Analysis Request Flow
```
1. User presses F2 (or auto-trigger)
2. content.js reads board (FEN) from DOM
3. content.js detects turn, castling rights
4. content.js -> chrome.runtime.sendMessage({ type: "analyze", data: { fen, depth, multipv } })
5. background.js -> POST /analyze to backend (with JWT if logged in)
6. backend returns moves with scores
7. background.js -> sendResponse(data) back to content.js
8. content.js renders arrows on SVG overlay
9. If auto-play: content.js simulates mouse drag after delay
```

### Authentication Flow
```
1. content.js checks stored token on load
2. If token exists: verify via background.js -> POST /refresh
3. If valid: auto-login, create panel
4. If invalid: show login modal
5. Login: content.js -> background.js -> POST /login
6. Token stored in chrome.storage.local + memory
7. Refresh scheduled every 90 minutes
```

### WebSocket Flow (Premium)
```
1. After auth, content.js opens WS connection
2. Analysis sent via WS instead of HTTP
3. Server sends progress updates (depth N...)
4. Final result received as "result" message
5. Falls back to HTTP on WS failure
```

---

## Feature Inventory

### Free Tier
- Manual analysis (F2)
- Depth up to 8
- Single best move (1 PV)
- Arrow visualization
- Board reading & FEN generation
- Stealth mode (F4)
- Multi-language support

### Premium Tier ($2.99/mo or $19.99 lifetime)
- Depth up to 25-30
- Up to 5 principal variations
- Auto-analysis (watches board for changes)
- Auto-play (simulates mouse moves)
- Anti-ban system (human-like delays and errors)
- Elo ceiling (play at specified strength)
- Auto-match (farm games automatically)
- Coach mode (move quality feedback)
- Hint system (5 per game)
- WebSocket analysis (faster)
- Engine reset

---

## Security Considerations

1. **Broad host permissions** (`https://*/*`) -- should be scoped to chess.com and API domain only
2. **JWT tokens in memory** -- cleared on service worker restart, but persisted in `chrome.storage.local`
3. **No CSP defined** in manifest
4. **Passwords sent in plaintext** over HTTPS (acceptable but no client-side hashing)
5. **`mode: "closed"` Shadow DOM** prevents external scripts from accessing panel
6. **Random DOM IDs** prevent fingerprinting by Chess.com
7. **isTrusted bypass** (`inject.js`) is detectable if Chess.com checks for `Proxy` objects
8. **Anti-ban throw game** -- deliberately loses games, which is itself a form of manipulation

---

## Potential Improvements

### Code Quality
- **Split content.js** (3,981 lines) into modules (auth, UI, analysis, anti-ban, coach, etc.)
- **Remove redundant `style.css`** -- panel uses Shadow DOM styles from `PANEL_STYLES` constant
- **Unify i18n systems** -- popup.js and content.js have separate, inconsistent language packs
- **Add German to popup.js** -- currently only TR/EN supported there
- **Add TypeScript** for better type safety across the codebase
- **Use a build system** (Webpack/Vite) for module bundling, minification, and source maps

### Functionality
- **Scope host_permissions** to only required domains
- **Add CSP** to manifest for defense in depth
- **Add error recovery** for WebSocket disconnections (auto-reconnect with backoff)
- **Persist coach mode stats** across page reloads
- **Add unit tests** for FEN generation, castling detection, score parsing
- **Add rate limiting** on client side to prevent accidental API spam

### UX
- **Add onboarding** for first-time users
- **Keyboard shortcut customization** instead of hardcoded F2/F3/F4
- **Panel resize** capability
- **Dark/light theme** options
- **Move history** persistence across sessions
