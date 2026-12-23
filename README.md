# Ashen Hearth

**A locked-room murder mystery for a table full of suspects—built as one self-contained HTML file.**

Ashen Hearth gives classic deduction a moody, atmospheric house: move between rooms, make suggestions, prove one another wrong, keep a private notepad, and be the first to name the case. It supports a single phone with clever rivals, shared play on the same device, or a live table of browser-connected phones.

## The experience

- **Two complete stories** — settle in for *Hearth Table* or open the larger, three-floor *Big-Party House*
- **Dynamic manor boards** — every case rearranges rooms, passages, starts, and floor layouts
- **21 original suspects** — from Sister Moss Vesper to Professor Lumen Ward
- **12 weapons and 15 rooms** — each with its own portrait, palette, and place in the mystery
- **Private deduction** — cards are dealt locally, private reveals stay private, and the notepad separates fact from suspicion
- **AI rivals** — deterministic case setup, reachable-move logic, suggestions, disproof, and accusations
- **Real-time phone play** — connect browsers directly with WebRTC and exchange an invite/answer as text
- **No account, server, or build step** — the full art set, styles, game engine, and interface live in the HTML

## Start playing

### Fastest route

Open `Ashen-Hearth (3).html` directly in a modern browser.

1. Choose a character and enter a name.
2. Select **Hearth Table** or **Big-Party House**.
3. Add people from the phone and tune the number of AI rivals.
4. Choose **Deal the case**.

The local save uses browser storage, so your current local case can be resumed after a refresh.

### Play from a local server

A static server is useful for reliable browser features and for WebRTC sessions:

```bash
python3 -m http.server 8080
```

Visit `http://localhost:8080/Ashen-Hearth%20(3).html`.

There are no dependencies to install and no build process to run.

## Play modes

| Mode | What it does |
| --- | --- |
| **Local table** | Pass a phone between human seats and fill the table with AI rivals |
| **Shared phone** | Add several guest names to one device and light up the active seat for turn-based play |
| **Browser-connected phones** | Host a live game and manually exchange WebRTC offer/answer text with other devices |

For browser-connected play, each participating phone opens the same HTML file, chooses **Join**, and follows the invite/answer exchange shown on screen. The phones need a modern browser with WebRTC support and should use the same Wi-Fi or a hotspot.

## How the case unfolds

The sealed case contains one suspect, one weapon, and one room. At the start of a turn:

1. Roll and move through the halls or enter a room.
2. Make a suggestion when standing in a room.
3. Each other seat gets a chance to privately disprove it.
4. Mark the public denials and private reveals in the notepad.
5. Accuse once the evidence is complete; a wrong accusation eliminates that seat from winning but it can still disprove suggestions.

The board includes room passages and stairs, so floor choice and reachability matter as much as the deduction itself. Zoom controls, follow/floor controls, the house log, rulebook, and reaction effects keep the table readable on a phone.

## Included interface details

- Responsive, touch-first board with pan and zoom
- Compact floor switcher and active-seat focus
- Animated character movement
- Automatically inferred notepad marks plus manual overrides
- Private card reveals and public denial tracking
- House log for the complete public turn history
- Embedded portrait and room artwork with no separate asset download
- Dark, warm palette with a Victorian gaming-table feel

## Lore and extensibility

The embedded game engine has a small lore format for titles, premises, characters, weapons, rooms, and story sizes. It understands ABI/version fields and preserves unknown blocks and extra keys during serialization, which makes custom content safe to add iteratively.

The built-in data lives in `Hearth.DEFAULT_LORE`, and the game uses `Hearth.parseLore(...)` and `Hearth.serializeLore(...)` around that content. Unknown fields are deliberately retained rather than discarded.

## Privacy

The HTML has no sign-in, analytics, remote account, or hosted game server. Local cases are stored in `localStorage`. Connected-phone game traffic uses direct WebRTC data channels between the participating browsers; the invite and answer strings are only used to establish that connection.

## Compatibility

Designed for current desktop and mobile browsers with support for:

- `RTCPeerConnection`
- `localStorage`
- Modern CSS features
- ES JavaScript features such as `structuredClone`

For the smoothest phone experience, serve it over HTTPS or localhost. HTTPS is especially important for Web Share and browser clipboard APIs.
