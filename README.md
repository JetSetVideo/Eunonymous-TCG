# Eunonymous-TCG

A deckbuilding battleground card game set in the Synthtopia universe. It runs in the browser
(HTML5, no build step) and ships a small Node.js server so two players on one network can play each other.

> Formerly `Synthopwars`. Saved decks still use the legacy `synthopwars_*` localStorage keys so old saves survive the rename.

![Main menu: Battle, Build Deck, Shop, World and other modes, with the NET PLAY panel on the right](docs/reviews/shots/01_title.png)

**Status:** playable prototype, game build `v1.2.0+b1` (`GAME_VERSION` 1.2.0, balance revision 1; see
[`docs/VERSIONING.md`](docs/VERSIONING.md)). Project page: <https://maximilien-pelletier.vercel.app/en/eunonymous>

**Contents:** [Quick start](#quick-start) · [Tests and QA](#tests-and-qa) · [Game overview](#game-overview) ·
[How to play](#how-to-play) · [Characters vs. Teams](#characters-vs-teams) · [Battlegrounds](#battlegrounds) ·
[Card design](#card-design) · [Tech stack](#tech-stack) · [Project structure](#project-structure) · [Docs](#docs) ·
[Known gaps](#known-gaps)

## Quick start

```bash
# Single player: open the file, nothing to install
open index.html              # macOS
xdg-open index.html          # Linux

# Two players on the same network
npm install                  # ws (room relay) + puppeteer-core (tests only)
npm start                    # = node server/lan-server.js: serves the game + room relay on :8787
```

Server options (from `server/lan-server.js`): `--port 9000` or `PORT=9000`; `--static-only` serves files without
rooms (`npm run serve`); health check `curl http://127.0.0.1:8787/health`. `./scripts/start-lan.sh` runs it in the
background with a pidfile (`--stop`, `--status`).

Both players open the LAN URL the server prints, then use the **◈ NET PLAY** panel (bottom-right): one clicks
**CREATE**, the other types the 4-letter room code and clicks **JOIN**. Walkthrough:
[`docs/LAN_SETUP.md`](docs/LAN_SETUP.md); macOS notes: [`docs/MAC_SETUP.md`](docs/MAC_SETUP.md) (Node 18+).

**Working on the code with an AI agent?** Read [`AGENTS.md`](AGENTS.md) (shared manual) and
[`COLLAB.md`](COLLAB.md) (handoff ledger).

## Tests and QA

```bash
npm test             # boots its own server, runs the relay + two-browser mirror suites, tears it down
npm run test:relay   # relay protocol only: rooms, joins, full-room rejection, /health
npm run test:mirror  # two headless browsers play a mirrored turn cycle
npm run qa           # responsive screenshot matrix + FPS, console errors, overflow -> tools/qa/out/REPORT.md
npm run qa:probe     # regression probes only (fast)
```

`puppeteer-core` never downloads a browser: it looks for Chrome, Chromium or Brave; force one with `CHROME_PATH`.
Details: [`docs/QA_HARNESS.md`](docs/QA_HARNESS.md).

## Game overview

**Genre:** deckbuilder / TCG battleground  
**Platform:** browser (HTML5), no build step: `index.html` loads plain scripts from `js/` and styles from `css/`  
**Core loop:** pick a Character, adjust your 40-card deck, choose a battleground, buy cards with
Hearthstone-style mana in the Bank Phase, then deploy and attack in the Combat Phase.

| | |
|---|---|
| Cards | 268 (`js/cards.js`) |
| Characters | 9, each with 8 signature cards |
| Teams (tribes) | 8 |
| Battlegrounds | 7 (6 Neo-Cities + The Gauntlet) |
| Start | 30 HP, 40-card deck (min. 20 creatures) |

## How to play

### 1. Pick a Character
Choose one of the **9 Characters** (table below). Each has 8 signature cards, a colour and a rating on
5 design axes (Cost, Stats, Engine, Choice, Tempo). Full design: [`docs/CARDS.md`](docs/CARDS.md).

### 2. Build or modify a deck
Your Character loads a ready-to-play 40-card starter deck (signature cards + Colorless picks). Edit it in the
Deck Builder (minimum 20 creatures). Every Colorless card (the original 8-Team pool) is open to any Character;
signature cards are locked to their own Character.

### 3. Choose a battleground
Each battleground changes one rule and has an animated visual theme: see [Battlegrounds](#battlegrounds).

### 4. Battle flow

**Bank Phase (Hearthstone-style mana)**
- Each turn, max mana is `max(2, min(turn, 10))` and fully refills; it never carries over.
- A market is revealed from the **Metadeck**: both players' decks shuffled together, 80 cards.
- The first player's very first turn shows 3 cards (to reduce first-player advantage); every other turn shows 5.
- Market cards are **never repeated** in the same game.
- Click a card to buy it (if you have the mana); it goes to your hand. Click **End Bank Phase** when done.

**Combat Phase**
- Drag cards from your hand onto the battlefield.
- **Creatures** take battlefield slots (up to 5). Each creature gets **1 attack per turn** (green pips).
- **Attack:** click your creature, then an enemy creature, an enemy structure or the enemy HP orb.
- **Taunt, Cover, Stealth, Flying** change what can be targeted.
- **Spells / Action cards** resolve on play and are consumed.
- **Structures** go into base slots (compact cards with HP bars).
- Click **End Turn** to pass.

**Priority:** rarer cards resolve first:
`mythic(5) > legendary(4) > epic(3) > rare(2) > uncommon(1) > common(0)`.

### 5. Win conditions
1. **Annihilation**: reduce enemy HP to 0.
2. **Domination**: hold 3+ structures for 3 consecutive turns.
3. **Combo Victory**: 5 different Teams on the field at once.
4. **Exodus**: the enemy draws 3 times from an empty deck (escalating fatigue damage).
5. **Timeout**: turn 30 reached, highest HP wins (exact tie = draw).
6. **Sudden Death**: from turn 31, both sides take 2 damage per turn until someone falls.
7. **Surrender**: forfeit from the battle menu.

Full rules: [`GAME_RULES.md`](GAME_RULES.md).

## Characters vs. Teams

Every card carries two independent tags (design doc: [`docs/CARDS.md`](docs/CARDS.md)):

- **Character** (which of the 9 classes you play) governs **deck legality**: only your Character's
  8 signature cards plus the shared Colorless pool can go in your deck.
- **Team** (tribe) governs **battlefield synergy**: every card carries one of the 8 Team tags, and 2+/3+
  same-Team creatures on the field grant Ally/Synergy bonuses.

### The 9 Characters
Axes are rated 1 (low) to 5 (high), from `js/characters.js`.

| Character | Colour | Cost·Stats·Engine·Choice·Tempo | Tagline |
|---|---|---|---|
| 🤖 Synthetic | Chrome Silver | 2·4·1·2·3 | “No flourish, no waste. The number on the chassis is the whole argument.” |
| 🦠 Memetic | Glitch Fuchsia | 2·1·5·5·2 | “An idea doesn't need a body to spread.” |
| ⚗️ Refinist | Refined Bronze | 5·5·2·2·1 | “Nothing is waste. Everything is one process away from being useful.” |
| 🕯️ Technopriest | Ritual Crimson | 4·3·4·2·2 | “The Machine God does not want your creature. It wants your creature's death.” |
| 🦾 Cyborg | Acid Lime | 1·3·1·2·5 | “You don't out-think the Redline. You get run over by it.” |
| 🌱 Biopure | Deep Jade | 3·4·3·3·1 | “Augment nothing. Grow everything.” |
| 👻 Ethereal | Periwinkle | 2·1·4·4·3 | “You cannot counter what isn't fully there yet.” |
| 🐝 Organizer | Indigo | 2·2·3·5·3 | “One of us is nothing. Forty of us is a supply chain.” |
| ♟️ Schemist | Shadow Violet | 3·2·5·3·2 | “The winning move was decided three turns before you noticed you were playing.” |

### The 8 Teams (tribal synergy; any Character can run these Colorless cards)
- **Overchargers** (red): aggression, speed, charge attacks
- **Fortress** (green): defence, tanks, regeneration
- **Control** (blue): disruption, mana drain, silence
- **Synergy** (purple): combo buffs, link chains
- **Economy** (gold): resource generation, late game
- **Chaos** (black): random effects
- **Synth Legends** (cyan): legendary synths, healing
- **Titanborn** (orange): large stats, mountain tokens

### Keywords
36 universal keywords plus 17 Character-locked keywords (e.g. Transmute, Replicate, Sacrament, Deploy,
Drift, Snare; one or two per Character). Full lists: [`GAME_RULES.md`](GAME_RULES.md) §6.

## Battlegrounds

From the `BATTLEGROUNDS` table in `index.html`.

| Battleground | Theme | Effect | Difficulty |
|---|---|---|---|
| Dalian Block | cyber-rain | Traps are hidden; spells cost +1 | Hard |
| Mashhad Megacity | desert storm | Creatures with Speed < 3 cannot attack on their first turn | Medium |
| London Reality | fog of war | Only the Battle Row is visible; the Base Row is hidden until attacked | Hard |
| Star Beijing | neon overload | Spells cost −1; creatures lose 1 HP per turn | Medium |
| Lahore Republic | golden hour | Healing doubled; structures regenerate 1 HP per turn | Easy |
| Future Odessa | gravity wells | Max hand size 7 (excess draws discarded); creatures −1 Speed | Hard |
| The Gauntlet | endless trial | No special rules: escalating opponents | Extreme |

## Card design

- **🪙 Cost**: golden coin, top-left (mana cost in the Bank Phase)
- **Name**: centred in the top bar, faction name in small text below
- **★ Stars**: 0–5 between art and type bar, common 0 … mythic 5 (also the resolution priority)
- **⚔ ATK** badge bottom-left and **🛡 DEF** badge bottom-right, outside the frame
- **Type bar**: inset look below the stars

## Tech stack

- Vanilla JavaScript (17 scripts in `js/`), HTML5 and 13 CSS files: no framework, no bundler
- Node.js server `server/lan-server.js`: static files + WebSocket room relay (`ws` ^8.18)
- Netcode: host-authoritative mirroring in `js/net.js`
- Tests: Node scripts in `test/`; browser tests with `puppeteer-core` ^25.3
- QA harness: `tools/qa/harness.js` (screenshots stamped with the build label)

## Project structure

```
index.html        game shell + battleground table
js/               game.js (engine), cards.js (268 cards), characters.js, factions.js, net.js (LAN netcode),
                  audio.js, vfx.js, shaders.js, version.js, …
css/              13 stylesheets (cards, battle, menu, setup, shaders, …)
assets/art/       card artwork
assets/lore/      universe text
server/           lan-server.js (static + WebSocket relay, default :8787)
scripts/          start-lan.sh (background launcher)
test/             run-all.js, lan-server-test.js, lan-browser-test.js, lan-security-test.js, …
tools/qa/         harness.js (screenshot matrix + probes)
docs/             design, rules, setup and QA docs (below)
```

## Docs

| File | What it covers |
|---|---|
| [`GAME_RULES.md`](GAME_RULES.md) | full rules, keywords |
| [`docs/CARDS.md`](docs/CARDS.md) | Characters, axes, Teams, Colorless pool |
| [`docs/GDD.md`](docs/GDD.md) | game design document |
| [`docs/LAN_SETUP.md`](docs/LAN_SETUP.md) · [`docs/MAC_SETUP.md`](docs/MAC_SETUP.md) | running two-player games |
| [`docs/QA_HARNESS.md`](docs/QA_HARNESS.md) | screenshots, metrics, probes |
| [`docs/VERSIONING.md`](docs/VERSIONING.md) | `GAME_VERSION` and `BALANCE_REVISION` |
| [`docs/ART.md`](docs/ART.md) · [`docs/AUDIO_VFX.md`](docs/AUDIO_VFX.md) | art, audio and VFX notes |
| [`CHANGELOG.md`](CHANGELOG.md) | change history |
| [`AGENTS.md`](AGENTS.md) · [`COLLAB.md`](COLLAB.md) | working on the repo with coding agents |

## Known gaps

From [`AGENTS.md`](AGENTS.md) §8:
- LAN play is host-authoritative mirroring: the guest is a display. Client-side prediction, reconnecting
  mid-match and more than 2 players are not implemented.
- The guest renders state directly and does not replay VFX, so it sees fewer effects than the host.
- `js/multiplayer.js` (friends/chat) is a cosmetic localStorage mock, unrelated to the real netcode in `js/net.js`.

## License

No license file yet (`package.json` declares ISC, but the repository has no `LICENSE`).
