# Kitchen Quiz Co-op — Memizy Kitchen (multiplayer plugin)

A self-contained **Memizy multiplayer plugin**: a cooperative **3D restaurant kitchen**. The host starts the session from Memizy; players on their phones control chefs in the kitchen, complete **orders** (Fridge → Prep/Stove → Service), and at quiz stations answer **questions from the study set** (OQSE items).

Single HTML page (`index.html`): manifest, styles, host/player logic, and a **Three.js** scene (boardwalk, sea, counters, NPCs).

https://memizy.github.io/multiplayer-memizy-kitchen/

## What the plugin does

- The **host** configures parameters and starts the game through Memizy; during play they see a live **dashboard** (game clock, team score, correct/wrong counts, orders completed, order list, players, activity feed).
- **Players** move in the kitchen, **claim** free orders, visit the correct station for the current step; at **Prep** and **Stove** they solve quiz questions from a personal queue; at **Fridge** and **Service** they perform one-shot actions (ingredients / hand-off).
- **Game time** is a global limit (minutes). When it runs out or the host taps **End Game**, `phase` becomes `finished` and everyone sees the **end-of-shift** score screens. Only **Close Room** on the host calls `sdk.host.endGame()` and hands final results to the Memizy platform.
- Orders are **refilled dynamically** (minimum active count, target up to roughly **2× player count**). Expired orders penalize both the **team** and the **claiming player** (when applicable).

## Tech stack

- **OQSE manifest** in `<script type="application/oqse-manifest+json">` — see `index.html` (plugin version, item types, `appSpecific.memizy.multiplayerSdk`).
- **`@memizy/multiplayer-sdk` v0.4.x** (import map in HTML): `sdk.host.*`, `sdk.player.*`, `sdk.room.*`, authoritative state, player actions.
- **Three.js** for the play space; DOMPurify, marked, and KaTeX for safe question rendering.

## Phases and roles

| Phase / screen | Host | Player |
|----------------|------|--------|
| Pre-game setup | `host-settings`, `pushSettings`, `hostReady` | — |
| Waiting | — | `player-wait`, `clientReady` |
| In game | `host-dash`, `startOrderTick` | `kitchen-screen`, 3D + HUD |
| Shift over | `host-finished` + leaderboard | `player-finished` + leaderboard |
| Close session | `Close Room` → `endGame` | receives platform teardown |

## Host settings (before start)

- **Seconds per question** — time limit for each quiz at a station.
- **Seconds per order** — timer on an active order card.
- **Game duration (minutes)** — whole match length (`gameTimeLeft` stored in seconds).
- **Shuffle questions** — randomize item order in the pool / per-player queues.

## Gameplay (short)

1. Player picks a **free order** in the HUD (or continues their own).
2. They follow the template steps (e.g. Fridge → Prep → Stove → Service).
3. **Fridge / Service**: no quiz; fridge copy reflects the **order name**.
4. **Prep / Stove**: `request_question` → host sends `your_question` → modal with timer; after submit, score and order step update from the result.
5. **Service** completion awards the **same point bundle** to team and delivering player; **expiry** deducts from team and from the claimer when the order was claimed.

Questions can **loop** (index modulo queue length) so a time-limited match does not end because the question pool ran dry.

## OQSE / manifest (summary)

| Field | Value in this plugin |
|-------|----------------------|
| Name | Kitchen Quiz Co-op |
| `pluginVersion` | 1.0.0 |
| `minOqseVersion` / `maxOqseVersion` | 0.1 / 1.99 |
| Item types | `mcq-single`, `mcq-multi`, `true-false`, `match-pairs`, `sort-items`, `short-answer` |
| Multiplayer SDK | `apiVersion` 0.4, players min 1 / max 30, portrait, late join & reconnect |

The full JSON lives in the manifest data island inside `index.html`.

## Deployment

Host the repo as static files (GitHub Pages, Cloudflare Pages, or any HTTP server). Serve the directory that contains `index.html`.

```bash
# local preview
python -m http.server 8080
# open http://localhost:8080/index.html
```

Outside a Memizy iframe, the SDK may offer a developer flow with mock host/player (depends on SDK version).

## Development

- All game logic is in **`index.html`** (inline JS). When editing, keep the manifest, import map, and **Memizy host** compatibility in mind.
- After changes, validate the manifest in the browser console:

```javascript
JSON.parse(document.querySelector('script[type="application/oqse-manifest+json"]').textContent)
```

## License and contributing

You may adapt the project under the license file in this repository (add an **MIT** `LICENSE` if missing).

When you change gameplay, update this README and verify behavior on **mobile** and on the **host dashboard**.

## Links

- [OQSE](https://github.com/memizy/oqse) — manifest and item specs  
- [Memizy](https://memizy.com)  
- [Multiplayer SDK](https://github.com/memizy/multiplayer-sdk) — `MemizyMultiplayerSDK` documentation
