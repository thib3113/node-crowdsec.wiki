# Performances

## Why the client yields to the event loop

Looping over decisions can be expensive, and a long synchronous loop blocks the
Node.js event loop. The client chooses to be a little slower in wall-clock time
but to leave the event loop free, so your HTTP server keeps serving requests.

### Example 1: a blocking loop

```typescript
// not awaited on purpose
const fn = async () => {
    console.log('start loop');
    console.time('loop');
    for (let i = 0; i < 1e5; i++) {
        // do something
    }
    console.timeEnd('loop');
};

fn();
console.log('do other things');
```

Logs:

```text
start loop
loop: 0.779052734375 ms
do other things
```

`do other things` only appears after the loop: the app is blocked while the
loop runs.

### Example 2: yielding with `setImmediate`

```typescript
import { setImmediate as setImmediatePromise } from 'node:timers/promises';

// not awaited on purpose
const fn = async () => {
    console.log('start loop');
    console.time('loop');
    for (let i = 0; i < 1e5; i++) {
        await setImmediatePromise();
    }
    console.timeEnd('loop');
};

fn();
console.log('do other things');
```

Logs:

```text
start loop
do other things
loop: 5852.944091796875 ms
```

The loop takes much longer, but the app stays responsive and other async work
can run in between iterations.

## Bouncer lookups

The bouncer does **not** scan every decision on each request. Decisions from the
stream are inserted into an in-memory numeric prefix index; a lookup walks up
the active mask lengths (`/32`, `/24`, ...) and stops at the first match. A `/32`
hit is a single map lookup, which keeps request handling fast even with tens of
thousands of decisions.

See [ADR-0002](https://github.com/thib3113/node-crowdsec/blob/main/docs/adr/0002-bouncer-decision-store.md)
for the design, measurements and alternatives.

## Stream and live mode

The decision stream is polled at `interval` (client) or `pollingInterval`
(middleware), 10 seconds by default. On a local miss, the optional live mode
checks the LAPI in the background and never delays the current request. See
[HTTP middleware](HTTP-Middleware).
