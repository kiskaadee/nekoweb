# Phase 1 Goal

Produce a **minimal, self-contained Node/Electron bridge** (~150–200 lines total) that boots the upstream HakuNeko engine headlessly inside a container and exposes it as a JSON-RPC 2.0 WebSocket server on port :9876. Nothing else — no persistence, no auth, no frontend concerns.

The Phase 1 milestone is met when you can send a raw WebSocket RPC call from your host machine and get connector/manga data back.
## 1. Electron bootstrap — `daemon/index.js`

This is the Electron main process entry point. Its job:

  • Call `app.disableHardwareAcceleration()` and set any flags needed to run Chromium headlessly inside `Xvfb`.
  • Wait for `app.whenReady()`.
  • Load HakuNeko's engine. 
	*Note: This is the part that requires upstream exploration. Look at HakuNeko's own main process to understand:* 
		*- how it  initialises its connector registry and,* 
		*- what object/module you can call methods on.*

  • Once the engine is initialised, call into `rpc-server.js` to start listening.

**Key thing to figure out first**: Browse [hakuneko’s source](https://github.com/manga-download/hakuneko), specifically `src/electron/`, or wherever the main process lives. We're looking for: 
- how connectors are loaded into memory and, 
- what API surface they expose programmatically.

## 2. JSON-RPC 2.0 WebSocket server — `daemon/rpc-server.js`

A plain ws (or websocket) server listening on 0.0.0.0:9876

For each incoming message:

1. Parse the JSON-RPC 2.0 envelope: `{ jsonrpc, id, method, params }`.
2. Dispatch to the appropriate HakuNeko engine call based on `method`
3. Reply with either: 
	`{ jsonrpc: "2.0", id, result }` or `{ jsonrpc: "2.0", id, error }`.

The seven methods to implement (from [ARCHITECTURE](../ARCHITECTURE.md)):

| Method            | Params                                | Returns              |
| ----------------- | ------------------------------------- | -------------------- |
| `getConnectors`   | —                                     | `ConnectorSummary[]` |
| `updateConnector` | `connectorId`                         | ack                  |
| `getMangas`       | `connectorId`                         | `MangaSummary[]`     |
| `searchManga`     | `connectorId`, `query`                | `MangaSummary[]`     |
| `getMangaFromURI` | `uri`                                 | `MangaSummary[]`     |
| `getChapters`     | `connectorId`, `mangaId`              | `ChapterSummary[]`   |
| `getPages`        | `connectorId`, `mangaId`, `chapterId` | `PageInfo[]`         |

Keep the shapes simple and consistent — the backend in Phase 2 will depend on them.
## 3. Container image — `deploy/Dockerfile.daemon`

Roughly in order:

1. Base image: A Debian/Ubuntu image with Node 22
2. System dependencies: `xvfb`, Chromium runtime deps (`libnss3`, `libatk1.0-0`, libgbm1, etc. — the standard Electron Linux dep list).    
3. Clone upstream HakuNeko: 
    `git clone https://github.com/manga-download/hakuneko.git` 
	— *optionally accept a `HAKUNEKO_REF `build arg for version pinning (ADR 0006).*
4. Install upstream deps: `npm install`, or `pnpm install` inside the cloned HakuNeko.
5. Copy your bridge: `COPY daemon/ /app/daemon/` and install its own deps (`ws` package, etc.).
6. Entrypoint: `xvfb-run -a electron /app/daemon/index.js` (or however you wire the paths together)
## Validation Test

Once the container is running, the Phase is complete when you can do this from your host:


```shell
# Using wscat or websocat

wscat -c ws://localhost:9876

# Send a JSON-RPC call
{
	"jsonrpc":"2.0",
	"id":1,
	"method":"getConnectors",
	"params":{}
}

# Expect a response like:
{
	"jsonrpc":"2.0",
	"id":1,
	"result":[{
		"id":"mangadex",
		"label":"MangaDex",
		...},...
	]
}

```

  

## Suggested Order of Attack

1. Read [HakuNeko upstream source](https://github.com/manga-download/haruneko/) → understand the connector API surface
2. Write `rpc-server.js` (pure Node, no Electron yet, mock the engine calls)
3. Write `index.js` (wire real HakuNeko engine into `rpc-server.js`)
4. Test locally with Electron directly (no Docker yet)
5. Write `Dockerfile.daemon`
6. Build and validate end-to-end inside the container  

Starting with the RPC server using mocked responses lets you nail the JSON-RPC envelope and dispatch logic before tackling the harder Electron bootstrapping problem.

## Watch-outs

  • `FetchWindowScript` **connectors** need a real `BrowserWindow` — Xvfb provides the virtual display for this. Without Xvfb, those connectors will silently fail or crash.

  • **Keep** `:9876` **strictly internal** — `docker-compose.yml` already has `nekoweb-daemon` on the `nekoweb-internal` network only, which is correct. Don't expose it on `proxy-net`.

  • **Don't put a `daemon/` directory entry in the compose file's `ports:` section** —it has no published ports by design.

  • **Version-pin HakuNeko** from day one with a build arg. Branch `master` is fine to start but you'll want reproducibility quickly.

---


## How to actually approach this phase? 

For Phase 1, our first goal is to **remove uncertainty** about HakuNeko itself. 

The RPC server is comparatively straightforward; the difficult part is discovering how the upstream Electron application actually initializes and exposes its connector system.

So we should approach Phase 1 as a small engineering investigation followed by implementation.

## Phase 1: what I'm actually trying to prove

The goal isn't:

> "Build a daemon."

It's:

 **Prove that HakuNeko can be embedded into a headless process and exposed through a small, stable RPC boundary that your FastAPI backend can consume later.**

Our final architecture should look roughly like:

```text
                    Phase 1

        ┌──────────────────────────────┐
        │     HakuNeko / Electron      │
        │                              │
        │  connector registry          │
        │  connector execution         │
        │  BrowserWindow / Chromium     │
        └──────────────┬───────────────┘
                       │
                 nekoweb adapter
                       │
        ┌──────────────▼───────────────┐
        │       JSON-RPC server        │
        │                              │
        │       WebSocket :9876        │
        └──────────────┬───────────────┘
                       │
                    WebSocket
                       │
                       ▼
                 future FastAPI
```

And importantly:

**For this phase, we don't need to know anything about users, authentication, SQLite, manga persistence, or the frontend.**

Those belong to later phases.

---

### Step 1 — Establish the upstream mental model

Before writing any code, answer these questions about **HakuNeko**:

**How does Electron start it?**

Find:

```text
Electron main process
       ↓
application initialization
       ↓
connector initialization
       ↓
renderer/browser infrastructure
```

We want to understand what HakuNeko does during startup.

Don't copy the whole startup sequence.

We're looking for the **minimum sequence necessary to make the engine usable programmatically**.

---

**Where does the connector registry live?**

We need to discover something conceptually like:

```js
const connectors = ...
```

or:

```js
ConnectorManager
ConnectorFactory
ConnectorRegistry
```

We need to determine:

```text
How do I get:

	all connectors
	        ↓
	specific connector
	        ↓
	connector methods
```

---

**What are the actual connector APIs?**

Our RPC layer is meant to expose:

```text
getConnectors
updateConnector
getMangas
searchManga
getMangaFromURI
getChapters
getPages
```

But **we should not assume that HakuNeko has exactly those methods**.

Our job is to establish the mapping:

```text
Nekoweb RPC API                    HakuNeko API

getConnectors       ─────────►  ???

updateConnector     ─────────►  ???

getMangas           ─────────►  ???

searchManga         ─────────►  ???

getMangaFromURI     ─────────►  ???

getChapters         ─────────►  ???

getPages            ─────────►  ???
```

That table is one of the most valuable artifacts we can produce during Phase 1.

If the upstream API doesn't map cleanly, **that's architectural information**.

---

### Step 2 — Build a tiny upstream experiment

Don't build the daemon yet.

Create a disposable experiment whose only purpose is:

> "Can I initialize HakuNeko and call one connector method from Node/Electron?"

For example, conceptually:

```text
experiments/
    hakuneko/
        inspect-connectors.js
```

The exact location doesn't matter.

The experiment should answer progressively:

```text
	Can Electron start?
	        ↓
	Can HakuNeko initialize?
	        ↓
	Can I access connectors?
	        ↓
	Can I select one connector?
	        ↓
	Can I call a connector method?
	        ↓
	Can I get useful data?
```

Don't try all seven RPC methods. Get **one** real connector operation working.

I'd aim for something like:

```text
	initialize HakuNeko
	       ↓
	find MangaDex
	       ↓
	search manga
	       ↓
	print result
```

If that works, you've removed the biggest technical uncertainty in Phase 1.

---

### Step 3 — Write down discoveries

Before writing the adapter, create a small implementation note.

Something like:

```text
HakuNeko integration notes
===========================

Electron entrypoint:
    ...

Initialization:
    ...

Connector registry:
    ...

Connector lookup:
    ...

Manga search:
    ...

Chapter retrieval:
    ...

Page retrieval:
    ...

BrowserWindow requirements:
    ...

Known limitations:
    ...
```

This doesn't necessarily need to become committed documentation.

The purpose is to stop ourselves from repeatedly rediscovering the upstream internals.

---

### Step 4 — Design the adapter boundary

Now we can think about our daemon.

The critical architectural idea is:

```text
HakuNeko API
     │
     │  DO NOT expose directly
     ▼
┌──────────────┐
│ HakuNeko     │
│ Adapter      │
└──────┬───────┘
       │
       │ normalized internal interface
       ▼
┌──────────────┐
│ RPC handlers │
└──────────────┘
```

We should **not** have `rpc-server.js` contain HakuNeko-specific calls everywhere.

Avoid:

```js
if (method === "getMangas") {
    hakuneko.someDeepInternalObject.connectorManager.foo.bar(...)
}
```

Instead:

```js
RPC
 │
 ▼
adapter.getMangas(...)
 │
 ▼
HakuNeko internals
```

This provides a very useful seam: If HakuNeko changes internally later, ideally we modify the adapter rather than the public RPC protocol.

---

### Step 5 — Implement the RPC server independently

Create the WebSocket server with a **fake engine** first.

For example:

```text
RPC request
    ↓
JSON parse
    ↓
validate JSON-RPC envelope
    ↓
dispatch
    ↓
engine method
    ↓
normalize result
    ↓
JSON-RPC response
```

At this point:

```js
engine.getConnectors()
```

can simply return mocked data.

We're testing the protocol, not HakuNeko.

We should verify:

- **Valid request:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getConnectors",
  "params": {}
}
```

- **Success:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [...]
}
```

- **Unknown method:**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "doesNotExist",
  "params": {}
}
```

should produce an appropriate JSON-RPC error.

- **Malformed JSON:** Shouldn't crash the daemon.

- **Engine exception:** Should become an RPC error rather than taking down the WebSocket server.

This is where we can make `rpc-server.js` boring.

**Boring is good here.**

---

### Step 6 — Replace the mock with HakuNeko

Now wire:

```text
mock engine
    ↓
real HakuNeko adapter
```

Don't simultaneously redesign the RPC protocol.

The RPC layer should already work.

We're changing only the implementation behind it.

Our test becomes:

```sh
wscat
  │
  ▼
WebSocket
  │
  ▼
RPC server
  │
  ▼
HakuNeko adapter
  │
  ▼
HakuNeko
  │
  ▼
real connector
```

---

### Step 7 — Get one vertical slice working

We don't actually need to implement all seven methods at once.

Get **one complete vertical slice** working first.

For example:

```js
getConnectors
```

If you can do:

```sh
host
 ↓
WebSocket
 ↓
JSON-RPC
 ↓
adapter
 ↓
HakuNeko
 ↓
connector registry
 ↓
real connector list
 ↓
JSON-RPC response
```

then we have proven the fundamental architecture.

Then implement:

```js
searchManga
```

Then:

```js
getChapters
```

Then:

```js
getPages
```

The remaining operations become progressively less uncertain.

---

### Step 8 — Deal with `BrowserWindow/Xvfb`

This is where the distinction between connector types matters.

Some HakuNeko connectors can presumably operate through ordinary HTTP/network logic.

Others require actual browser execution.

So our Phase 1 investigation should establish:

```sh
Connector
    │
    ├── HTTP/API based
    │
    └── BrowserWindow based
```

We need to demonstrate that the latter actually works under the intended environment:

```sh
Electron
   ↓
Chromium
   ↓
Xvfb
   ↓
BrowserWindow
```

This is why we should not start with Docker.

First prove:

```sh
xvfb-run electron ...
```

works locally.

Then containerize it.

---

### Step 9 — Containerize only after local Electron works

Our progression should be:

```text
                    Level 1
              HakuNeko experiment
                     │
                     ▼
                    Level 2
            Electron + real adapter
                     │
                     ▼
                    Level 3
             WebSocket RPC server
                     │
                     ▼
                    Level 4
               Xvfb integration
                     │
                     ▼
                    Level 5
                  Docker
                     │
                     ▼
                    Level 6
             end-to-end validation
```

Don't introduce Docker while you're still trying to figure out whether HakuNeko's internal API is usable.

Otherwise debugging becomes:

```text
Is HakuNeko broken?
Is Electron broken?
Is Xvfb broken?
Is Docker broken?
Is Node broken?
Is my adapter broken?
Is networking broken?
```

That's unnecessarily difficult.

---

## What "Done" actually means

Phase 1 completion criteria will be defined as:

### Required

- [ ]  HakuNeko can initialize without its normal interactive UI.

- [ ]  We can access its connector registry programmatically.
   
- [ ]  We can invoke at least one real connector.

- [ ]  Our adapter isolates HakuNeko internals from the RPC protocol.
   
- [ ]  WebSocket JSON-RPC 2.0 server works.

- [ ]  The seven agreed RPC methods are implemented.
   
- [ ]  Errors don't crash the daemon.

- [ ]  Browser-dependent functionality works under Xvfb.
   
- [ ]  Docker image builds reproducibly.

- [ ]  Container starts successfully.
   
- [ ]  Host can connect to the daemon.

- [ ]  At least one real manga → chapter → page flow works end-to-end.    

### Explicitly **not** required

```text
❌ authentication
❌ users
❌ SQLite
❌ Alembic
❌ FastAPI
❌ frontend
❌ manga persistence
❌ download history
❌ queues
❌ notifications
❌ progress persistence
❌ deployment through Traefik
```

Those belong elsewhere.

---

## Our actual first session


1. Read the relevant ADR

Understand why the daemon exists and what boundary it is supposed to provide.

2. Read `docs/ARCHITECTURE.md`

Specifically the daemon/RPC section.

3. Clone/inspect HakuNeko

Find:

```text
Electron entrypoint
connector loading
connector registry
one connector implementation
manga/search API
```

4. Write the integration notes

Produce the mapping:

```text
RPC method → HakuNeko operation
```

5. Run one tiny Node/Electron experiment

The only goal:

> **Can I programmatically retrieve a real connector/manga from HakuNeko?**

Stop there.

---

## Notes

HaruNeko's engine is not a pure Node.js backend module running in Electron's Main Process. It is designed to run **inside an Electron Renderer process** (Chromium browser context) because: 

1. It uses ES Modules (`.mjs`), Web APIs (`fetch`, `DOMParser`, `window.Request`, `Headers`, DOM querying, `eval`).
2. It interacts with Electron via `@electron/remote` (`electron.remote.BrowserWindow`) to spawn hidden windows for Cloudflare / DDoS-Guard challenge solvers (`FetchWindowScript`/`FetchWindowPreloadScript`). 
3. Connectors run in the rendered context where browser DOM and network hooks are available

### **Key files**: 

#### `src/app/main.js`: 
- The entry point for the electron `main` process. 
- Creates an `App` instance and calls `run()`.

#### `src/app/App.js`: 

- Initializes configs, cache manager, updater and `ElectrnBootstrap`.

1. Initialization and Dependency Wiring (`constructor`): 
	- The constructor acts as a composition root. It instantiates `_configuration`, `_logger`, an argument extractor `_extractor`, update managers, and the Electron wrapper (`_electron `).