# ⛓ Madrasi Chess

A chess.com-style fairy-chess variant where a piece **attacked by an enemy of the same type is
paralyzed** — frozen until the attack lifts. Play vs a ~1000 bot.

👉 **[Read the full rules](./RULES.md)**

## Features
- ♟ Full legal chess engine (castling, en passant, promotion, checkmate).
- ⛓ The Madrasi twist: same-type observation paralyzes pieces (can't move, capture, or give
  check); kings are immune. Paralyzed pieces are shown greyed-out with a ⛓ icon.
- 🤖 ~1000-rated bot that respects paralysis, with human-like imperfection.
- 🎨 chess.com-style UI — real "neo" pieces, green/cream board, drag/click, legal dots, arrows,
  right-click highlights, premoves, promotion picker, move list, flip, resign, sounds.
- 📖 In-page rules panel; delayed, dismissable result dialog.

## Running it
Single self-contained HTML file — no build, no dependencies, no network. `open index.html`.
