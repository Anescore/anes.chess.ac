ANES CHESS ACADEMY — prototype v0.2

Open index.html in a modern browser while connected to the internet.
This is a browser-based prototype, not yet a published Android app.

Included:
- Legal chess rules through chess.js: castling, en passant, promotion, checkmate, stalemate and draws.
- Select-and-move board, undo, new game, board flip.
- Local two-player games and a Play vs Computer mode powered by Stockfish 19 lite single-threaded.
- Engine-backed Game Review with approximate move labels and a clearly labelled estimated accuracy score.
- Learning topics, progress dashboard and local browser save.
- PWA manifest and service worker.

Internet is required to load chess.js and Stockfish from their CDNs. The Stockfish worker uses the Stockfish.js 19.0.2 lite single-threaded build. First engine load downloads about 1.7 MB of WASM. On low-powered phones, analysis may take time.

Analysis limitations:
- This prototype compares depth-10 evaluations before and after moves; its accuracy score is an estimate, not Chess.com's formula.
- Move labels are simplified thresholds. It does not award “Brilliant” because that needs more sophisticated sacrifice/context checks.
- The computer opponent searches to depth 9.
- It currently supports standard chess only.

To install as an Android PWA, host the folder over HTTPS, open it in Chrome, then use the browser menu > Add to Home screen / Install app.
