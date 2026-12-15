[![npm version](https://img.shields.io/npm/v/express-mongodb.svg)](https://www.npmjs.com/package/express-mongodb)
[![CI](https://img.shields.io/github/actions/workflow/status/biggora/express-mongodb/ci.yml?branch=master)](https://github.com/biggora/express-mongodb/actions)
[![Node.js](https://img.shields.io/node/v/express-mongodb.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

# express-mongodb

MongoDB and Mongoose session store for [express-session](https://www.npmjs.com/package/express-session) with TypeScript definitions and dual ESM/CommonJS support.

This package targets Node.js `>=22`, Express 5, `express-session`, MongoDB Driver 7, and Mongoose 9.

## Installation

```sh
npm install express-mongodb express-session mongodb
```

For the Mongoose adapter, install Mongoose as well:

```sh
npm install mongoose
```

## Native MongoDB Usage

```js
import express from "express";
import session from "express-session";
import { MongoClient } from "mongodb";
import { MongoSessionStore } from "express-mongodb";

const app = express();
const client = new MongoClient("mongodb://localhost:27017/test");
await client.connect();

app.use(session({
    secret: "replace-this-secret",
    resave: false,
    saveUninitialized: false,
    store: new MongoSessionStore({
        client,
        dbName: "test",
        collectionName: "session"
    })
}));

app.get("/", (req, res) => {
    req.session.views = (req.session.views || 0) + 1;
    res.json({ views: req.session.views });
});

app.listen(3000);
```

You can also pass a `Db` instance or use the factory helper `createMongoSessionStore`:

```js
import { createMongoSessionStore } from "express-mongodb";

const store = createMongoSessionStore({
    db: client.db("test"),
    collectionName: "session"
});
```

## Mongoose Usage

```js
import express from "express";
import session from "express-session";
import mongoose from "mongoose";
import { MongooseSessionStore } from "express-mongodb";

const app = express();
const connection = await mongoose.createConnection("mongodb://localhost:27017/test").asPromise();

app.use(session({
    secret: "replace-this-secret",
    resave: false,
    saveUninitialized: false,
    store: new MongooseSessionStore({
        connection,
        collectionName: "session"
    })
}));
```

The Mongoose adapter uses `connection.collection(collectionName)` directly. It does not create a Mongoose model and does not close the supplied connection. A factory helper `createMongooseSessionStore(options)` is also exported.

## CommonJS Compatibility

Named exports are available through `require`:

```js
const {
    MongoSessionStore,
    MongooseSessionStore,
    createMongoSessionStore,
    createMongooseSessionStore
} = require("express-mongodb");
```

The old callable factory is kept only as a deprecated migration aid:

```js
const legacyFactory = require("express-mongodb");
const MongooseStore = legacyFactory(express);
```

The `express` argument is ignored. New code should use `MongoSessionStore` or `MongooseSessionStore` directly with `express-session`.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `collectionName` | `session` | MongoDB collection used for session documents. |
| `collection` | `undefined` | Deprecated alias for `collectionName`. |
| `ttlSeconds` | `1209600` | Fallback expiration when `session.cookie.expires` is absent. |
| `autoCreateTtlIndex` | `true` | Creates `{ expiresAt: 1 }` with `{ expireAfterSeconds: 0 }`. |
| `clearIntervalSeconds` | `0` | Deprecated compatibility cleanup interval for expired documents. |
| `clear_interval` | `undefined` | Deprecated alias for `clearIntervalSeconds`. |

The default collection name is `session`.

Invalid option values (empty `collectionName`, non-positive/non-finite `ttlSeconds`, or negative/non-finite `clearIntervalSeconds`) throw a `RangeError` during construction.

Store methods (`get`, `set`, `destroy`, `touch`, `all`, `length`, `clear`) use Node-style callbacks. Operation errors are reported through those callbacks, so provide callbacks when you need to observe failures. Non-string session IDs are rejected with a `TypeError` to prevent NoSQL operator injection, and `all()` returns a null-prototype object (`Object.create(null)`) to prevent prototype pollution.

## Expiration Behavior

Session documents are stored as:

```js
{
    _id: sid,
    session,
    expiresAt,
    updatedAt
}
```

`expiresAt` is calculated from `session.cookie.expires` when it is a valid `Date` or ISO date string. Otherwise, the store uses `ttlSeconds`. `get`, `all`, and `length` ignore expired sessions; `get` also deletes an expired document opportunistically.

MongoDB TTL cleanup is the primary expiration mechanism. `clearIntervalSeconds` and `clear_interval` exist for compatibility and should not be needed in new applications. If you enable periodic cleanup, call `store.stopCleanupTimer()` during shutdown to clear the interval timer.

## Development & Testing

```sh
npm run typecheck
npm run build
npm test
```

Unit tests run against an in-memory MongoDB instance via `mongodb-memory-server` and do not require a local MongoDB daemon.

## Manual Smoke Test

Start MongoDB locally at `mongodb://localhost:27017/test`, build the package, and run the smoke app:

```sh
npm run build
node demo/store.js
```

Optional environment variables: `MONGODB_URI`, `PORT`, and `SESSION_SECRET`.

Open `http://localhost:3000`. The app writes sessions to the `mysession` collection and returns the current session counter (`views`) plus the stored session count (`sessionCount`).

## License

MIT
