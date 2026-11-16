# The current user

Once a request is authenticated, its user is available in your handlers and in your services, without passing it from function to function.

The code runs in [current-user.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/current-user.e2e.spec.ts).

## In a handler

```ts
// orders.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Auth, AuthContext, CurrentAuth, CurrentUser } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('orders')
export class OrdersController {
    @Get()
    @Auth()
    list(
        @CurrentUser() user: User, // the user
        @CurrentUser('email') email: string, // one of its properties
        @CurrentAuth() auth: AuthContext<User>, // everything the guard knows
    ) {
        return { email, strategy: auth.strategy, scopes: auth.scopes };
    }
}
```

`@CurrentAuth()` returns the **auth context**:

| Property    | Description                                                       |
| ----------- | ----------------------------------------------------------------- |
| `user`      | the authenticated user                                            |
| `strategy`  | the strategy that authenticated it: `jwt`, `session`, `apikey`... |
| `namespace` | its [namespace](Auth-Providers#users-and-admins-namespaces)       |
| `scopes`    | its [scopes](Scopes)                                              |
| `info`      | the information of the strategy (e.g. the verified token payload) |
| `transport` | `http`, `graphql`, `ws` or `rpc`                                  |

Both decorators return `undefined` when the request is not authenticated (a `@Public()` route, or one that is not `required`). They work on controllers, [resolvers](GraphQL), [gateways](WebSockets) and [microservice handlers](Microservices).

## In a service

Inject `AuthContextService`: it returns the user of the request being handled, even deep in your services, and after any `await`.

```ts
// orders/orders.service.ts
import { Injectable } from '@nestjs/common';
import { AuthContextService } from 'nestjs-authentication';

import { User } from '../users/user';

@Injectable()
export class OrdersService {
    constructor(private readonly auth: AuthContextService<User>) {}

    async create(item: string) {
        await new Promise((resolve) => setTimeout(resolve, 10)); // e.g. a database call: the user is still there after
        const user = this.auth.getUserOrFail(); // throws a 401 if the request is not authenticated
        return { item, ownerId: user.id, via: this.auth.get()?.strategy };
    }
}
```

```ts
// orders/orders.controller.ts
import { Body, Controller, Post } from '@nestjs/common';
import { Auth } from 'nestjs-authentication';

import { OrdersService } from './orders.service';

@Controller('orders')
export class OrdersController {
    constructor(private readonly orders: OrdersService) {}

    @Post()
    @Auth()
    create(@Body() body: { item: string }) {
        return this.orders.create(body.item); // no user parameter
    }
}
```

| Method              | Returns                                              |
| ------------------- | ---------------------------------------------------- |
| `getUser()`         | the user, or `undefined`                             |
| `getUserOrFail()`   | the user, or throws an `UnauthorizedException` (401) |
| `get()`             | the auth context, or `undefined`                     |
| `isAuthenticated()` | `true` if the request is authenticated               |

The service is a normal singleton: no request-scoped providers. It works with Node's `AsyncLocalStorage`, set by an interceptor that the `AuthModule` registers for the whole application. Turn it off with the `context: false` module option if you do not need it (the decorators keep working).

## In a job or a script

Code that runs outside of a request (a queue job, a cron, a migration script) can run as a user:

```ts
// jobs/reorder.job.ts
import { Injectable } from '@nestjs/common';
import { runWithAuthContext } from 'nestjs-authentication';

import { OrdersService } from '../orders/orders.service';
import { UsersService } from '../users/users.service';

@Injectable()
export class ReorderJob {
    constructor(
        private readonly users: UsersService,
        private readonly orders: OrdersService,
    ) {}

    // called by your queue or your cron, with the id of the user
    async run(userId: string) {
        const user = await this.users.findById(userId);
        if (user === undefined) {
            return undefined;
        }
        return await runWithAuthContext({ user, strategy: 'job', transport: 'job' }, () => this.orders.create('book'));
    }
}
```

Inside the function given to `runWithAuthContext()`, `AuthContextService` returns this user: `OrdersService.create()` works the same as in a request. The same function is useful in [unit tests](Testing#test-a-service-that-reads-the-current-user).

---

**Previous:** [Custom transports](Custom-Transports) · **Next:** [Testing](Testing)
