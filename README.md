# 📖 Book Cricket

A browser-based version of the classic schoolyard game "Book Cricket" — flip a page, read the last digit, bat like it's recess.

## Rules

Flip open a page. Take the **last digit** of the page number:

| Digit | Result |
|---|---|
| 0 | OUT |
| 1, 2, 3, 4, 6 | Runs scored |
| 5, 7, 8, 9 | Dot ball (no runs) |

Each innings is a 6-ball over (ends early if you're out). Two innings per match — whoever scores more wins.

## Modes

- **vs AI** — choose to bat or bowl first, the computer auto-plays its over.
- **2 Players (Room Code)** — one player creates a room and shares the 4-character code, the other joins. Each plays a 6-ball over; scores are compared at the end.

## Running it

It's a single self-contained file — no build step, no dependencies.

```bash
git clone <this-repo>
cd <this-repo>
open index.html   # or just double-click it
```

## Deploying to GitHub Pages

1. The game is already named `index.html`, ready to serve from the repo root.
2. Push to a repo, then in **Settings → Pages**, set the source to your default branch / root.
3. Your game will be live at `https://<username>.github.io/<repo>/`.

## ⚠️ About the "Room Code" multiplayer

The 2-player room-code mode syncs state through `window.storage`, an API that's only available inside Claude's artifact preview. **It will not work once deployed to GitHub Pages**, since that's static hosting with no backend to sync two players' devices.

To make online multiplayer work on GitHub Pages, swap the `window.storage.get` / `.set` calls in the script (search for `ROOM` and `storage`) for a small realtime backend, e.g.:

- [Firebase Realtime Database](https://firebase.google.com/docs/database) (free tier, easiest to wire up)
- [Supabase Realtime](https://supabase.com/docs/guides/realtime)

Both just need you to swap the two storage functions for reads/writes against a `rooms/<code>` path — the rest of the game logic doesn't need to change.

## License

MIT — do whatever you like with it.
