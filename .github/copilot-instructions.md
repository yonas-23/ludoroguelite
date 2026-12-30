# Copilot instructions

## Build, run, and lint

- Dependencies are managed separately for the root, `Client/`, and `Server/`.
- Install every package set from the repository root:

  ```sh
  npm install
  # or, without running other lifecycle scripts:
  npm run install:all
  ```

- Run the client and server together from the repository root:

  ```sh
  npm run dev
  ```

- Run only the client or server:

  ```sh
  npm run client
  npm run server
  ```

- The root-level scripts can also build or lint the client:

  ```sh
  npm run build
  npm run lint
  cd Client
  npx eslint src/components/Board.jsx
  ```

- The individual package scripts remain available:

  ```sh
  cd Client
  npm run dev
  ```

  ```sh
  cd Client
  npm run build
  npx eslint src/components/Board.jsx
  ```

- Start the server:

  ```sh
  cd Server
  npm install
  npm start
  ```

  The server listens on `PORT` or `SERVER_PORT`, then port `4000` by default. It serves `Client/dist` and exposes `/health`.

- For local development, run Vite on `5173` and the server on `4000`. Set `VITE_SERVER_URL` to use a different Socket.IO server; otherwise the client uses `localhost:4000` in development and `window.location.origin` in production.
- Build the client before starting the server when testing the production-static-server path.
- No automated test runner or test script is configured. Do not report `npm test` or a single-test command as available; verify behavior with a build/lint or direct manual playtesting instead.

## Architecture

- This is a small browser game with a React/Zustand client and an Express/Socket.IO server. Rooms and live game state are held in server memory via `Server/src/rooms.js`; they are not persisted.
- `Server/src/index.js` owns HTTP/Socket.IO startup, health serving, and serving the built client. Socket event names and acknowledgements are wired in `Server/src/socketHandlers.js`.
- `Server/src/game/engine.js` is the authoritative turn-state and action state machine: dice, legal moves, captures, cards, bonuses, winners, and removals.
- `Server/src/game/moves.js` calculates legal token moves and captures. `Server/src/game/board.js` maps token zones and steps to board positions.
- `Server/src/game/cards.js` and `shared/cardPool.js` implement card drawing and effects. Shared game constants live in `shared/constants.js`; card and engine data crossing the client/server boundary must remain plain serializable objects.
- The client is mounted in `Client/src/main.jsx`. `Client/src/App.jsx` handles the top-level lobby/game split and modal lifecycle.
- `Client/src/hooks/useSocket.js` connects Socket.IO, registers events, reconnect/rejoin behavior, and sound triggers. Socket payload listeners update the Zustand store in `Client/src/store/gameStore.js`.
- `Client/src/components/Board.jsx` renders the SVG board and animates moves. `move`/`bonus` actions are sent through the store; the server returns canonical state and separate event payloads for animation.
- `sessionStorage` key `ludo-session` stores the per-tab room code and player ID so refresh/reconnect can call `room:rejoin`. It is intentionally per-tab state, not a durable account or room database.

## Repository conventions

- Source files are ES modules (`"type": "module"`); use `import`/`export` and include `.js` extensions in server-side relative imports.
- The client imports shared constants through the `@shared` Vite alias, such as `@shared/constants`. In server and card code, shared modules are imported with paths such as `../../../shared/constants.js`.
- Socket actions use room/player IDs in payloads and acknowledge setup actions such as `room:create`, `room:join`, `room:rejoin`, and `game:start`. Turn mutations are event-driven: `turn:roll`, `roll:choose`, `turn:move`, `bonus:step`, `card:pick`, and `card:target`.
- Treat the server game state as authoritative. Card offers, pending targets, roll choices, bonus steps, and winner state are represented in `state` and mirrored into the Zustand store by `setState`; use targeted store handlers for event animation and ephemeral UI state.
- Every mutating server action should preserve the action guards used in `engine.js` and return `{ error: ... }` for invalid state/action combinations. Socket handlers emit canonical `game:state` after successful mutations and emit specific event payloads for rolls, moves, card offers, targets, and game over.
- Token positions use zones rather than screen coordinates: `base`, `track`, `home_column`, and `home`. Track movement uses a 52-cell loop and `START_CELL` color offsets. The finish route is 56 steps; `moves.js` enforces exact-roll entry to home.
- Card definitions contain names, rarity, target, effect metadata, and English/Amharic text. Runtime card behavior is implemented by IDs or `fx` records in `cards.js`; adding a card that needs new behavior requires both the card pool entry and server effect handling.
- When changing shared constants or board coordinates, update both game rules and board rendering: server movement is in [Server/src/game/](/home/yonas/projects/ludoroguelite/Server/src/game) while SVG coordinates and track/home-column layout are in [Client/src/components/Board.jsx](/home/yonas/projects/ludoroguelite/Client/src/components/Board.jsx).
