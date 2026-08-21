# AGENTS.md

## Cursor Cloud specific instructions

This repo is **adonis-queue-pro**, a library (AdonisJS v4 addon), not a runnable
application. It is a worker-based job queue backed by **Redis** via Kue and
Kue-Scheduler. There is no HTTP server, no build step, and no bundler.

### Services

- **Redis (required):** the Kue/Kue-Scheduler backing store. It is installed in
  the environment snapshot but is **not** started automatically on boot. Start it
  before doing anything with the queue:
  `redis-server --daemonize yes` then verify with `redis-cli ping` (expects `PONG`).
  Defaults used by the lib: `127.0.0.1:6379`, db `0`, key prefix `adonis:queue`.

### Install / lint / test / build

- Install: `npm install` (no lockfile is committed; this is the update script).
- Lint: none configured (no ESLint/Prettier).
- Build: none (plain CommonJS JavaScript, no transpile).
- Test: `npm test` is only a placeholder stub that intentionally errors. The real
  spec suite lives in a **separate** repo (`ReactiveXYZ-Dev/adonis-queue-pro-test`)
  and is run with `adonis test` inside that host app. Do not expect tests here.

### Running / smoke-testing the library

Because this is an addon, "running it" means exercising it from an AdonisJS app (or
a mock of one). The `Driver` (`src/queue/Driver.js`) only needs two Adonis services:
`app.use('Adonis/Src/Config')` (must answer `.get('queue.connection')` and
`.get('queue.consumerPath')`) and `app.use('Adonis/Src/Helpers')` (must answer
`.appRoot()`). Core end-to-end flow:

1. `const Queue = new Driver(app)`
2. `await Queue.processing()` — loads consumers from `queue.consumerPath` and starts
   listening (the consumer dir must exist or it rejects).
3. `Queue.dispatch(new SomeProducer(data), 'now')` — enqueues via Redis; the matching
   consumer's `handle()` runs. Also supports `'every 2 seconds'` / `'2 seconds from now'`.

Consumer and producer classes must share the same `static get type()` value.

### Gotchas

- `package.json` `"main": "index.js"` points at a file that does not exist. Consume
  the addon via its provider/command paths (`providers/QueueProvider`, etc.), not the
  main entry.
- The dependencies (kue, kue-scheduler) are old (2018-era) but install and run fine on
  the current Node.js. `npm audit` reports vulnerabilities from these transitive deps;
  that is expected and unrelated to setup.
