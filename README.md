# Nyxilum Chat

*[Українською](README.uk.md)*

A live group chat in the browser, written **entirely in
[NyxilumLang](https://github.com/Faneraiy14/NyxilumLang)** — a
homegrown programming language with a bytecode compiler and a
stack-based VM. No external libraries under the hood — just
`httpServer`+WebSocket and `dbOpen` from the language's own standard
library.

Part of [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.md), my personal software brand.

Flagship project #3 of the Nyxilum ecosystem: it proves the language
can handle not just request-response (like
[Nyxilum Paste](https://github.com/Faneraiy14/nyxilum-paste)) and not
just push to a single viewer (like
[Nyxilum Control Center](https://github.com/Faneraiy14/nyxilum-control-center)),
but real one-to-many real-time broadcasting.

## Why this isn't a trivial rehash

Every WebSocket connection in `httpServer` is a separate thread with
ITS OWN copy of the global variables (the same mechanism `spawn()`
uses). A plain global "connected clients" array wouldn't work here —
mutations on one thread aren't visible on another.

The solution: [NyxilumDb](https://github.com/Faneraiy14/NyxilumDb) — a
handle that isn't copied between threads (it stays TRULY shared, and is
thread-safe internally). All messages are written to it as a single
log (key = timestamp plus a random "tail" for uniqueness without a
shared counter or a data race), and each connection polls the database
itself once every 300ms and forwards to the client only what it hasn't
seen yet. The same trick as `wsLiveHandler` in Control Center, just
generalized from "one value" to "a log of all messages" — which is why
it really does broadcast to everyone connected, not just one viewer.

Verified with a live test on two simultaneous WebSocket clients
(Node.js): a message from client A really does reach B, and a client
that connects later immediately sees the history.

## Running it

Requires a built [NyxilumNode](https://github.com/Faneraiy14/NyxilumNode) (`nx`):

```bash
nx main.nx
```

Port 8090 by default, data in `./data`. The port is configurable:

```bash
PORT=3000 nx main.nx
```

Open `http://localhost:8090` in several browser tabs — messages from
one appear instantly in the rest.

## Architecture

A single file (`main.nx`):

- `chatHtml()` — the page with the input field and message list, a WS
  client in plain JS (`WebSocket`, no libraries)
- `wsChatHandler(ws, req)` — the heart of the app: receives messages
  from its own client (`wsReceive` with a timeout — doubling as both
  the polling tick and a live disconnect detector), writes to the
  database, broadcasts updates
- Received messages are inserted via `textContent`, not `innerHTML` —
  protection against stored XSS with no manual escaping
- `trimHistory()` — the log doesn't grow forever (capped at 200
  messages)

## License

MIT — Faneraiy14.
