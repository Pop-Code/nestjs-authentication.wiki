# Protect routes

This page shows how to require an authenticated user on a route, make routes public, and choose the response of a rejected request.

It builds on the [Getting started](Getting-Started) app. The code runs in [protect-routes.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/protect-routes.e2e.spec.ts).

## 1. Say what `@Auth()` does

In the module, `defaults` is what `@Auth()` does when it has no options. Most applications set it once:

```ts
// app.module.ts
import { AuthModule, ScryptEncryptor, unauthorized } from 'nestjs-authentication';

AuthModule.forRoot({
    encryptor: new ScryptEncryptor(),
    jwt: { secretOrKey: process.env.JWT_SECRET, algorithms: ['HS256'] },
    defaults: {
        strategies: { jwt: {} }, // a bearer token...
        required: true, // ...is required...
        exceptionFactory: unauthorized({ challenge: 'Bearer' }), // ...else a 401
    },
});
```

| Default option     | Meaning                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| `strategies`       | how to authenticate the request: here, with a token                                              |
| `required: true`   | a request that is not authenticated is rejected. Without it, it reaches the handler with no user |
| `exceptionFactory` | the error of a rejected request. Without it, a 403 Forbidden                                     |

## 2. Protect a controller

```ts
// orders/orders.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Auth, CurrentUser, Public } from 'nestjs-authentication';

import { User } from '../users/user';

@Auth() // every route of the controller: the defaults of the module
@Controller('orders')
export class OrdersController {
    @Get()
    list(@CurrentUser() user: User) {
        return { owner: user.email, orders: [] };
    }

    @Get('catalog')
    @Public() // anyone; the user is set when the request has a valid token
    catalog(@CurrentUser() user?: User) {
        return { personalized: user !== undefined };
    }
}
```

What the clients get:

```bash
curl localhost:3000/orders -H "authorization: Bearer $TOKEN"
# 200 {"owner":"john@example.com","orders":[]}

curl -i localhost:3000/orders
# 401 Unauthorized
# WWW-Authenticate: Bearer

curl localhost:3000/orders/catalog
# 200 {"personalized":false}
curl localhost:3000/orders/catalog -H "authorization: Bearer $TOKEN"
# 200 {"personalized":true}
```

- `@Auth()` on a class protects all its routes. On a method, only that route.
- `@Public()` never rejects. It still reads the token when there is one, so `@CurrentUser()` can personalize the response.
- A route without `@Auth()`, `@Public()` or `@RequireScopes()` is not touched by the guard: it is public.

## 3. Change the options of a route

The options of `@Auth()` on a method override the ones of the class, which override the `defaults`. `strategies` replaces the list; the other options are merged:

```ts
// auth.controller.ts
import { Controller, Post } from '@nestjs/common';
import { Auth, CurrentUser } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('auth')
export class AuthController {
    @Post('login')
    @Auth({ strategies: { emailpassword: {} } }) // an email and a password instead of a token; still required, still 401
    login(@CurrentUser() user: User) {
        return { email: user.email };
    }
}
```

| Option                  | Description                                                | Default                    |
| ----------------------- | ---------------------------------------------------------- | -------------------------- |
| `strategies`            | the strategies to try, in order, with their options        | `{}`                       |
| `fromSession`           | tries the user of the [session](Sessions) first            | `false`                    |
| `saveSession`           | saves the user into the [session](Sessions): a login route | `false`                    |
| `keepSessionInfo`       | with `saveSession`: keeps the data of the session          | `false`                    |
| `required`              | rejects the requests that are not authenticated            | `false`                    |
| `exceptionFactory`      | the error of a rejected request                            | a 403                      |
| `scopeExceptionFactory` | the error when the [scopes](Scopes) are missing            | a 403 `Insufficient scope` |

## 4. Or protect every route

With `globalGuard: true`, every route uses the `defaults`, including the routes without decorator. Mark the public ones with `@Public()`:

```ts
// app.module.ts
AuthModule.forRoot({
    globalGuard: true,
    defaults: { strategies: { jwt: {} }, required: true, exceptionFactory: unauthorized() },
});
```

```ts
// health.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Public } from 'nestjs-authentication';

@Controller('health')
export class HealthController {
    @Get()
    @Public()
    health() {
        return { ok: true };
    }
}
```

Choose `globalGuard: true` when almost everything is private: a route you forget to decorate is protected, not open.

## Errors

| Situation                                                | Response                                                          |
| -------------------------------------------------------- | ----------------------------------------------------------------- |
| `required`, and no strategy authenticated the request    | 403 Forbidden, or the error of `exceptionFactory`                 |
| authenticated, but without the required scopes           | 403 `Insufficient scope`, or the error of `scopeExceptionFactory` |
| a login with an unknown namespace (`?namespace=unknown`) | 404                                                               |
| a strategy fails (e.g. the database is down)             | 500, with the error in the logs                                   |

`unauthorized()` returns a 401 Unauthorized, the right status for a request without valid credentials. With `challenge: 'Bearer'`, the response has a `WWW-Authenticate: Bearer` header. On GraphQL, WebSockets and microservices, the errors are converted for the transport (see their pages).

To return another error, write your own factory:

```ts
import { UnauthorizedException } from '@nestjs/common';
import { AuthExceptionFactory, toTransportException } from 'nestjs-authentication';

export const loginRequired: AuthExceptionFactory = (_context, transport) =>
    toTransportException(new UnauthorizedException('Please log in'), transport);
```

## Without the decorators

You can also create a guard on a route. It does not use the `defaults`:

```ts
import { Controller, Get, UseGuards } from '@nestjs/common';
import { AuthGuard, CurrentUser, unauthorized } from 'nestjs-authentication';

@Controller('legacy')
export class LegacyController {
    @Get()
    @UseGuards(new AuthGuard({ strategies: { jwt: {} }, required: true, exceptionFactory: unauthorized() }))
    legacy(@CurrentUser('email') email: string) {
        return { email };
    }
}
```

Prefer the decorators: the routes are shorter, use one configuration, and their [scopes are listed](Scopes#list-the-scopes-of-the-application).

---

**Previous:** [Concepts](Concepts) · **Next:** [Users](Auth-Providers)
