# Custom transports

A **transport** tells the guard where the credentials of a request are. The library has one for each kind of NestJS request: http, GraphQL, WebSockets and microservices. You need your own only in two cases:

1. **Your credentials are somewhere else** than where the built-in transport looks: e.g. your microservice messages carry their token in `data.meta.token`, not in `data.headers`.
2. **The library does not know the kind of request**: a NestJS integration with its own context type (a bot framework, a job runner that runs guards...).

The code runs in [custom-transports.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/custom-transports.e2e.spec.ts).

## What a transport does

For each request, the guard asks the transports, in order, which one `supports()` it. The first one that does builds the **request**: an object with `headers`, `query`, `body` and `session`. The [strategies](Custom-Strategies) read their credentials from this object, whatever the kind of request: the `jwt` strategy reads `request.headers.authorization`.

```ts
interface AuthTransport {
    readonly name: string; // given to @CurrentAuth() (auth.transport) and to the exception factories
    supports(context: ExecutionContext): boolean; // does it handle this kind of request?
    getRequest(context: ExecutionContext): AuthRequest; // { headers, query?, body?, session? }
    getResponse?(context: ExecutionContext): any; // for the strategies that write a response (redirects)
}
```

Two rules for `getRequest()`:

- **Return the same object for the same request.** The guard stores the user on it, and the decorators (`@CurrentUser()`) read it from it. `RequestCache` does it for you: give it a key that is the same for one request (the message, the update...).
- **Lowercase the header names**, like http does: `authorization`, not `Authorization`. `createRequest()` and `normalizeHeaders()` do it.

## Example 1: the token in another place

The messages of this microservice carry their token in `data.meta.token`:

```ts
// the client
client.send('orders.list', { meta: { token }, page: 1 });
```

The transport puts it in the `authorization` header, where the `jwt` strategy reads it:

```ts
// meta-token.transport.ts
import { ExecutionContext } from '@nestjs/common';
import { AuthRequest, AuthTransport, createRequest, RequestCache, toAuthorization } from 'nestjs-authentication';

export class MetaTokenTransport implements AuthTransport {
    // the name of the built-in transport: the errors are still converted to RpcException
    readonly name = 'rpc';
    private readonly requests = new RequestCache();

    supports(context: ExecutionContext): boolean {
        return context.getType() === 'rpc';
    }

    getRequest(context: ExecutionContext): AuthRequest {
        const data = context.switchToRpc().getData();
        // one request per message: the guard and the decorators share it
        return this.requests.get(data, () => {
            const authorization = toAuthorization(data?.meta?.token); // 'abc' -> 'Bearer abc'
            return createRequest(undefined, {
                headers: authorization ? { authorization } : {},
                body: data,
            });
        });
    }
}
```

Register it in the module: it is tried before the built-in transports.

```ts
// orders.module.ts
import { Module } from '@nestjs/common';
import { AuthModule } from 'nestjs-authentication';

import { MetaTokenTransport } from './meta-token.transport';

@Module({
    imports: [
        AuthModule.forRoot({
            // ...the options of Getting started
            transports: [new MetaTokenTransport()],
        }),
    ],
})
export class OrdersModule {}
```

The handlers do not change: `@Auth()` and `@CurrentUser()` work as on the [Microservices](Microservices) page. A message without token is rejected with `{ status: 401, message: 'Unauthorized' }`.

**The name matters.** The errors are converted for WebSockets and microservices according to the name of the transport (`ws`, `rpc`). Keep `rpc` when you replace the microservice transport; with another name, the error is not converted and the client gets an internal error.

## Example 2: a new kind of request

A bot framework calls your NestJS handlers with its own context type, `bot`, and gives them the update it received. The transport builds a request from the update; a [custom strategy](Custom-Strategies) then reads the id of the user:

```ts
// bot.transport.ts
import { ExecutionContext } from '@nestjs/common';
import { AuthRequest, AuthTransport, createRequest, RequestCache } from 'nestjs-authentication';

export class BotTransport implements AuthTransport {
    readonly name = 'bot';
    private readonly requests = new RequestCache();

    supports(context: ExecutionContext): boolean {
        return context.getType<string>() === 'bot';
    }

    getRequest(context: ExecutionContext): AuthRequest {
        const update = context.getArgByIndex(0); // what the framework gives to the handler
        return this.requests.get(update, () =>
            createRequest(undefined, { headers: { 'x-bot-user': String(update.from.id) }, body: update }),
        );
    }
}
```

```ts
// bot.strategy.ts
import { Injectable } from '@nestjs/common';
import { AuthStrategy, AuthStrategyContext } from 'nestjs-authentication';

@Injectable()
export class BotStrategy implements AuthStrategy {
    readonly name = 'bot';

    async authenticate({ request }: AuthStrategyContext) {
        const botUserId = request.headers['x-bot-user'];
        // look up your user by its id in the bot platform
        return botUserId === '42' ? { user: { id: 42 }, namespace: 'bot' } : undefined;
    }
}
```

Register both, then use `@Auth({ strategies: { bot: {} } })` on the handlers of the framework:

```ts
AuthModule.forRoot({ transports: [new BotTransport()] }),
AuthModule.registerStrategies([BotStrategy]),
```

Where the framework puts its data (`getArgByIndex(0)`) depends on the framework: read its documentation, or log `context.getArgs()` once.

## Register a transport

| Where                                | Applies to                                                                    |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| `AuthModule.forRoot({ transports })` | every guard and every decorator (recommended)                                 |
| `@Auth({ transports })`              | the guard of this route only; `@CurrentUser()` still uses the registered ones |

The transports of the module are kept for the whole process: in tests that create several applications, call `AuthTransports.reset()` between them.

## Helpers

| Helper                                          | Description                                                                                             |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `createRequest(base, { headers, query, body })` | builds a request; `base` gives the properties it does not have (e.g. the session of an upgrade request) |
| `RequestCache`                                  | `get(key, create)`: the same request for the same key                                                   |
| `normalizeHeaders(headers)`                     | lowercases the names, converts the values (Buffer, number) to strings                                   |
| `toAuthorization(token)`                        | adds `Bearer ` to a token without a scheme                                                              |

---

**Previous:** [Microservices](Microservices) · **Next:** [The current user](Auth-Context)
