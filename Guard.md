# Protect routes

The `AuthGuard` authenticates the requests with the [strategies](Strategies) and checks the [scopes](Scopes). The `AuthModule` registers it as a global guard: you configure the routes with decorators, without `@UseGuards()`.

## Decorators

| Decorator                 | On                  | Effect                                                                                     |
| ------------------------- | ------------------- | ------------------------------------------------------------------------------------------ |
| `@Auth(options?)`         | a class or a method | authenticates the route; without options, uses the `defaults` of the module                |
| `@Public()`               | a class or a method | authenticates the request if it has credentials (so `@CurrentUser()` works), never rejects |
| `@RequireScopes(...)`     | a class or a method | requires an authenticated request with all the scopes, see [Scopes](Scopes)                |
| `@RequireAnyScope(...)`   | a class or a method | requires an authenticated request with one of the scopes                                   |
| `@CurrentUser(property?)` | a parameter         | the authenticated user (or one of its properties), `undefined` if not authenticated        |
| `@CurrentAuth()`          | a parameter         | the [auth context](Auth-Context): user, strategy, namespace, scopes                        |

A route without any of the first four decorators is not handled by the guard, unless `globalGuard: true`.

## Defaults

Configure what `@Auth()` does once, in the module:

```ts
AuthModule.forRoot({
    jwt: { secretOrKey: process.env.JWT_SECRET, algorithms: ['HS256'] },
    defaults: {
        strategies: { jwt: {} }, // a bearer token
        fromSession: true, // or the session
        required: true, // reject the others...
        exceptionFactory: unauthorized({ challenge: 'Bearer' }), // ...with a 401
    },
});
```

The options of `@Auth()` on a class override the defaults, and the ones on a method override the class. `strategies` replaces the strategies; the other options are merged:

```ts
@Auth() // the defaults
@Controller('orders')
export class OrderController {
    @Get()
    list() {} // the defaults

    @Get('catalog')
    @Public() // anyone; @CurrentUser() is set when there is a token
    catalog(@CurrentUser() user?: User) {}

    @Post('import')
    @Auth({ strategies: { apikey: {} } }) // an API key, still required, still 401
    import() {}
}
```

### Protect every route

With `globalGuard: true`, every route uses the `defaults`, and `@Public()` opts out:

```ts
AuthModule.forRoot({ globalGuard: true, defaults: { strategies: { jwt: {} }, required: true } });

@Controller()
export class HealthController {
    @Get('health')
    @Public()
    health() {}
}
```

## Options

| Option                  | Description                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| `strategies`            | the strategies to try, in order, with their options: `{ jwt: {}, emailpassword: { session: true } }` |
| `fromSession`           | tries the user of the session first, see [Sessions](Sessions)                                        |
| `required`              | rejects the requests that are not authenticated. Default `false`: they go through without a user     |
| `exceptionFactory`      | the error of a rejected request. Default: 403 Forbidden. `unauthorized()` gives a 401                |
| `scopeExceptionFactory` | the error when the scopes are missing. Default: 403 `Insufficient scope`                             |
| `transports`            | [transports](Transports#your-own-transport) for this guard only                                      |

The options of a strategy: `session: true` stores the user in the session (a login), `keepSessionInfo`, `scope` (OAuth scopes), and the options of the strategy itself.

The first strategy that authenticates the request wins. Its auth info is in `request.authInfo[strategyName]`.

## Errors

| Situation                                                          | Default response                                               |
| ------------------------------------------------------------------ | -------------------------------------------------------------- |
| `required` and no strategy authenticated the request               | 403 Forbidden, or the `exceptionFactory` error                 |
| authenticated, but without the required scopes                     | 403 `Insufficient scope`, or the `scopeExceptionFactory` error |
| the namespace of the request does not exist (`?namespace=unknown`) | 404                                                            |
| a strategy fails (database down...)                                | the error (500)                                                |
| `fromSession` without a session middleware                         | 500 `Login sessions require session support`                   |

A 401 is the right status for a request without valid credentials, so most applications set `exceptionFactory: unauthorized()`. With `challenge`, the response has a `WWW-Authenticate` header. On websockets and microservices, the errors are converted to a `WsException` / `RpcException`.

Write your own factory: `(context, transport) => Error`.

## Per route, without decorators

You can also create a guard per route. It does not use the `defaults`:

```ts
@UseGuards(new AuthGuard({ strategies: { jwt: {} }, required: true }))
```

`AuthGuard.withDefaults()` returns a guard class with your defaults:

```ts
export const ApiGuard = AuthGuard.withDefaults({ strategies: { jwt: {} }, required: true, exceptionFactory: unauthorized() });

@UseGuards(new ApiGuard())
```

The decorators are recommended: the routes are easier to read, and [`AuthScopes`](Scopes#list-the-scopes-of-the-application) lists their scopes.

---

**Previous:** [Getting started](Getting-Started) · **Next:** [Users](Auth-Providers)
