# Chess Analysis Board (local Stockfish)

A self-contained chess analysis site that runs entirely on your machine:
interactive board with legal moves, a local Stockfish engine, evaluation bar,
top-3 engine lines, best-move arrows, FEN import, and PGN/FEN export.

## Run it

Browsers block Web Workers from `file://` pages, so serve it over localhost:

```
cd C:\Users\darren\chess-analysis
python -m http.server 8000
```

Then open <http://localhost:8000> — or just double-click `start.bat`.

## Files

- `index.html` — the whole app (board UI, eval bar, UCI engine wiring)
- `chess.min.js` — chess.js rules engine (legal moves, FEN/PGN)
- `engine/stockfish.js` — Stockfish engine (runs as a Web Worker, no server needed)

## Features

- Click-to-move with legal-move dots, last-move highlight, check highlight
- Live Stockfish analysis: eval bar, score, top-3 lines in SAN, arrows on the board
- Depth selector (10–26), "Play best move" button
- Move list with click-to-jump and ←/→ keyboard navigation; branching truncates future moves
- Paste any FEN to analyze, copy FEN/PGN out, flip board, undo
- Pawns auto-promote to queen

## Fair play

This is an analysis/study tool. Don't use it during live rated games on
Chess.com/Lichess etc. — that's against their fair-play rules and can get
accounts banned. Use it for post-game review and practice instead.
