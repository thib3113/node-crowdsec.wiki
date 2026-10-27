# Register a watcher from the API

A watcher can be registered without running `cscli` on the LAPI host. This is
useful for containers, auto-scaling deployments and tests.

## Register with the static helper

```typescript
import { WatcherClient } from 'crowdsec-client';

await WatcherClient.registerWatcher({
    url: 'https://crowdsec.lan',
    machine_id: 'node-watcher',
    password: 'myPassword'
});
```

## Register with a client instance

You can also create a client with the target credentials, then call
`registerWatcher()`:

```typescript
import { WatcherClient } from 'crowdsec-client';

const watcherClient = new WatcherClient({
    url: 'https://crowdsec.lan',
    auth: {
        machineID: 'node-watcher',
        password: 'myPassword'
    }
});

await watcherClient.registerWatcher({
    machine_id: 'node-watcher',
    password: 'myPassword'
});
```

Depending on your LAPI configuration, the watcher may need to be validated on
the LAPI host before it can log in:

```bash
cscli machines validate node-watcher
```

## Auto-registration

If the LAPI enables `api.server.auto_registration`, pass the registration token
when registering:

```typescript
await watcherClient.registerWatcher({
    machine_id: 'node-watcher',
    password: 'myPassword',
    registration_token: process.env.CROWDSEC_REGISTRATION_TOKEN
});
```

Use the client instance method for this: it forwards `registration_token` to the
LAPI. The token and the allowed source ranges are configured on the LAPI; see
the [machines documentation](https://docs.crowdsec.net/u/user_guides/machines_mgmt/#machine-auto-validation).

## Login, and register on failure

A registered watcher is not necessarily authorized yet. To make startup
idempotent, try to log in first and register only when the LAPI rejects the
credentials:

```typescript
import { CrowdSecServerError, WatcherClient } from 'crowdsec-client';

const machineID = 'node-watcher';
const password = 'myPassword';

const watcherClient = new WatcherClient({
    url: 'https://crowdsec.lan',
    auth: {
        machineID,
        password
    }
});

try {
    await watcherClient.login();
} catch (e) {
    if (e instanceof CrowdSecServerError && e.code === 401) {
        // The LAPI refused the credentials: try to register them.
        try {
            await watcherClient.registerWatcher({
                machine_id: machineID,
                password
            });
        } catch (registerError) {
            if (registerError instanceof CrowdSecServerError && registerError.code === 403) {
                throw new Error('watcher seems already registered');
            }

            throw registerError;
        }
    } else {
        throw e;
    }
}

// Use the watcher.
```

Observed error messages:

- login failure: `ent: machine not found`
- registration failure: `"message": "user 'node-watcher': user already exist"`

Matching on these messages is not future-proof; prefer the HTTP status code
(`401` / `403`).

## Clean up

Delete the current watcher from the LAPI with:

```typescript
await watcherClient.deleteWatcher();
```

Or, without a client instance:

```typescript
await WatcherClient.deleteWatcher({
    url: 'https://crowdsec.lan',
    machine_id: 'node-watcher',
    password: 'myPassword'
});
```
