# Custom strategies

A strategy reads some credentials from a request and returns the user. Write your own for credentials the built-in strategies do not handle: API keys, signed links, a header set by a proxy...

This page writes an **API key** strategy. The code runs in [custom-strategies.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/custom-strategies.e2e.spec.ts).

## 1. The API clients

Each client of your API gets a key. Two rules:

- **Generate the keys randomly**, never by hand: 32 random bytes (256 bits) cannot be guessed.
- **Store a hash of the key, never the key**: if your database leaks, the keys stay secret. Show the key once, when you create it.

```ts
// api-keys/api-clients.service.ts
import { Injectable } from '@nestjs/common';
import { createHmac, randomBytes, randomUUID } from 'crypto';

export interface ApiClient {
    id: string;
    name: string;
    keyHash: string; // the HMAC of the key: the key itself is never stored
    scopes: string[];
}

@Injectable()
export class ApiClientsService {
    // your table of clients, with an index on keyHash
    private readonly clients = new Map<string, ApiClient>();
    // a secret of the server, not stored with the clients (an environment variable, a vault...)
    private readonly pepper: string;

    constructor() {
        const pepper = process.env.API_KEY_PEPPER;
        if (pepper === undefined || pepper.length < 32) {
            throw new Error('API_KEY_PEPPER must be set (at least 32 characters)');
        }
        this.pepper = pepper;
    }

    /** Creates a client and returns its key: show it once to the client, it cannot be found again. */
    create(name: string, scopes: string[]): { client: ApiClient; key: string } {
        const key = `sk_${randomBytes(32).toString('base64url')}`; // 256 random bits
        const client: ApiClient = { id: randomUUID(), name, keyHash: this.hash(key), scopes };
        this.clients.set(client.keyHash, client);
        return { client, key };
    }

    async findByKey(key: string): Promise<ApiClient | undefined> {
        return this.clients.get(this.hash(key));
    }

    private hash(key: string): string {
        return createHmac('sha256', this.pepper).update(key).digest('hex');
    }
}
```

**Why a fast hash here, and scrypt for the passwords?** A slow hash (scrypt, argon2) protects values that people choose, which an attacker can guess by trying millions of candidates. A random 256 bits key cannot be guessed, however fast the hash, so SHA-256 is enough, and fast: it runs on every request. The HMAC adds the pepper: with the database alone, an attacker cannot even test a key. The `sk_` prefix makes the keys easy to recognize (in logs, by secret scanners).

```ts
// api-keys/api-keys.module.ts
import { Module } from '@nestjs/common';

import { ApiClientsService } from './api-clients.service';

@Module({
    providers: [ApiClientsService],
    exports: [ApiClientsService],
})
export class ApiKeysModule {}
```

## 2. The strategy

A strategy implements `AuthStrategy`: a `name`, and `authenticate()`.

```ts
// api-keys/api-key.strategy.ts
import { Injectable } from '@nestjs/common';
import { AuthStrategy, AuthStrategyContext, AuthStrategyResult } from 'nestjs-authentication';

import { ApiClient, ApiClientsService } from './api-clients.service';

@Injectable()
export class ApiKeyStrategy implements AuthStrategy<ApiClient> {
    readonly name = 'apikey'; // the name to use in @Auth()

    constructor(private readonly clients: ApiClientsService) {}

    async authenticate({ request }: AuthStrategyContext): Promise<AuthStrategyResult<ApiClient> | undefined> {
        const key = request.headers['x-api-key'];
        if (typeof key !== 'string') {
            return undefined; // no API key: the next strategy is tried
        }
        const client = await this.clients.findByKey(key);
        if (client === undefined) {
            return undefined; // a wrong key: the authentication fails
        }
        return { user: client, namespace: 'api', scopes: client.scopes };
    }
}
```

`authenticate()` returns:

- **a result** when the credentials are valid: the guard stops there, and the route gets this user
- **`undefined`** when there are no credentials, or they are wrong: the guard tries the next strategy of the route, then rejects the request if it is `required`
- **throws** for the other errors (the database is down): the request fails with this error

| Result property | Description                                           |
| --------------- | ----------------------------------------------------- |
| `user`          | the authenticated user, client, device... (required)  |
| `namespace`     | the kind of user, in the [auth context](Auth-Context) |
| `scopes`        | the [scopes](Scopes) of the request                   |
| `info`          | anything else, available in `@CurrentAuth()`          |

`request` has `headers`, `query`, `body` and `session` on every transport: the same strategy works on http, [GraphQL](GraphQL), [WebSockets](WebSockets) and [microservices](Microservices). The context also has `transport`, `options` (the options of the strategy in `@Auth()`) and `executionContext`.

## 3. Register it

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { AuthModule } from 'nestjs-authentication';

import { ApiKeysModule } from './api-keys/api-keys.module';
import { ApiKeyStrategy } from './api-keys/api-key.strategy';

@Module({
    imports: [
        // AuthModule.forRoot(...), as in Getting started
        ApiKeysModule,
        AuthModule.registerStrategies([ApiKeyStrategy], [ApiKeysModule]), // the modules of its dependencies
    ],
})
export class AppModule {}
```

## 4. Use it

```ts
// reports.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Auth, AuthContext, CurrentAuth } from 'nestjs-authentication';

@Controller('reports')
export class ReportsController {
    @Get()
    @Auth({ strategies: { apikey: {}, jwt: {} } }) // an API key, or a token
    list(@CurrentAuth() auth: AuthContext) {
        return { strategy: auth.strategy, namespace: auth.namespace, scopes: auth.scopes };
    }
}
```

```bash
curl localhost:3000/reports -H "x-api-key: $API_KEY"   # a key returned by create()
# 200 {"strategy":"apikey","namespace":"api","scopes":["orders:read"]}

curl localhost:3000/reports -H "authorization: Bearer $TOKEN"
# 200 {"strategy":"jwt","namespace":"default","scopes":[]}

curl localhost:3000/reports -H 'x-api-key: wrong'
# 401
```

The strategies are tried in their order in `@Auth()`. `@CurrentAuth()` tells you which one authenticated the request, so a route can behave differently for API clients and users.

## Replace a built-in strategy

A strategy registered with the name of a built-in one (`jwt`, `emailpassword`, `session`) replaces it. It is useful in [tests](Testing#replace-a-strategy).

---

**Previous:** [Sessions](Sessions) · **Next:** [Passport strategies](Passport-Strategies)
