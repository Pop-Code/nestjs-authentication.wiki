# Scopes and roles

A **scope** is a permission, written as a string: `orders:read`, `orders:write`, `role:admin`... A request gets its scopes from its token, or from the roles of its user. A route requires them with `@RequireScopes()`.

The code runs in [scopes.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/scopes.e2e.spec.ts).

## Require scopes

```ts
// orders/orders.controller.ts
import { Controller, Delete, Get, Post } from '@nestjs/common';
import { Auth, RequireAnyScope, RequireScopes } from 'nestjs-authentication';

@Auth()
@Controller('orders')
export class OrdersController {
    @Get()
    @RequireScopes('orders:read')
    list() {
        return { orders: [] };
    }

    @Post()
    @RequireScopes('orders:read', 'orders:write') // all of them
    create() {
        return { created: true };
    }

    @Delete(':id')
    @RequireAnyScope('orders:admin', 'role:admin') // at least one
    remove() {
        return { removed: true };
    }
}
```

- A route that requires scopes requires an authenticated request (even without `required: true`).
- On a class and on a method, both requirements apply.
- A granted `orders:*` covers `orders:read` and `orders:write`; `*` covers everything.
- A request without the scopes gets a 403:

```json
{ "statusCode": 403, "message": "Insufficient scope", "error": "Forbidden" }
```

Change this error with the `scopeExceptionFactory` option of `@Auth()` or of the `defaults`.

## Scopes from the token

The `scope` claim of a [token](JWT) (space separated), or `scp` / `scopes` (an array). Give them when you sign the token, in the `login()` route of [Tokens (JWT)](JWT#2-issue-a-token-on-login):

```ts
return { token: this.jwt.signUser(user, { expiresIn: '1h', scope: ['orders:read', 'orders:write'] }) };
```

The tokens of the [identity providers](Identity-Providers) usually have a `scope` or `scp` claim: configure the scopes of your API at the provider.

## Scopes from the roles of the user

The `scopes` option of the module adds scopes to every authenticated request. Here, the roles of the user become `role:<name>` scopes:

```ts
// users/user.ts
export class User {
    constructor(
        public id: string,
        public email: string,
        public passwordHash: string,
        public roles: string[] = [], // e.g. ['admin']
    ) {}
}
```

```ts
// app.module.ts
import { AuthModule } from 'nestjs-authentication';

import { User } from './users/user';

AuthModule.forRoot({
    // ...the options of Getting started
    scopes: (auth) => (auth.user as User).roles.map((role) => `role:${role}`),
});
```

Now `@RequireAnyScope('orders:admin', 'role:admin')` lets an admin delete an order, with any token. The function receives the [auth context](Auth-Context) (`user`, `strategy`, `namespace`...): you can give different scopes to API keys and users, and it may return a promise (to read permissions from a database).

Read the scopes of a request with `@CurrentAuth()`: `auth.scopes`.

## List the scopes of the application

The `AuthScopes` service lists the scopes used by the decorators of your controllers, resolvers and gateways. Use it for a consent screen, a form to create API keys, or a documentation page:

```ts
// scopes.controller.ts
import { Controller, Get } from '@nestjs/common';
import { AuthScopes, Public } from 'nestjs-authentication';

@Controller('scopes')
export class ScopesController {
    constructor(private readonly scopes: AuthScopes) {}

    @Get()
    @Public()
    list() {
        return { required: this.scopes.all('required') };
    }
}
```

```bash
curl localhost:3000/scopes
# {"required":["orders:admin","orders:read","orders:write","role:admin"]}
```

- `all('required')`: the scopes of `@RequireScopes()` and `@RequireAnyScope()`
- `all('requested')`: the `scope` option of the strategies in `@Auth()` (the OAuth scopes of [passport strategies](Passport-Strategies))
- `getDeclarations()`: each scope, with where it is declared (`OrdersController.create`)

---

**Previous:** [Passport strategies](Passport-Strategies) · **Next:** [GraphQL](GraphQL)
