# Guard

`AuthGuard` authenticates the request with the [strategies](Strategies) and checks the [scopes](Scopes). Use it in two ways.

## Global guard and decorators (recommended)

The `AuthModule` registers `AuthGuard` as a global guard. Configure the routes with decorators, no `@UseGuards()`:

```ts
AuthModule.forRoot({
    jwt: { secretOrKey: process.env.JWT_SECRET },
    // the options of @Auth() when it has none
    defaults: { strategies: { jwt: {} }, fromSession: true, required: true, exceptionFactory: unauthorized() },
});

@Auth() // the defaults
@Controller('orders')
export class OrderController {
    @Get()
    list() {}

    @Get('public')
    @Public() // authenticates if possible, never rejects
    publicList(@CurrentUser() user?: User) {}

    @Post('import')
    @Auth({ strategies: { apikey: {} } }) // overrides the class
    import() {}
}
```

- `@Auth(options)` on a class or a method: the options of the method override the ones of the class, which override the `defaults`.
- `@Public()`: the request is authenticated when it has credentials (so `@CurrentUser()` works), but never rejected.
- `@RequireScopes()` / `@RequireAnyScope()`: see [Scopes](Scopes).
- The global guard does nothing on a route without these decorators, unless `globalGuard: true`: then all the routes use the `defaults` (opt out with `@Public()`).

It works on controllers, GraphQL resolvers and websocket gateways. The decorators also apply the guard to the route (NestJS < 12 does not apply the global guards to the gateways); the global guard and the route guard authenticate the request once.

## Per route

```ts
@UseGuards(new AuthGuard({ strategies: { jwt: {} }, fromSession: true, required: true }))
```

## Options

| Option        | Description                                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `strategies`  | the [strategies](Strategies) to try, in order, with their options (`session`, `keepSessionInfo`, `scope`, and the options of each strategy) |
| `fromSession` | restores the user from the session first (requires a session middleware, see [Sessions](Sessions))                                          |
| `required`    | `true`: rejects the requests that are not authenticated (403). `false` (default): they go through without a user                            |

The first strategy that authenticates the request wins: `request.user` and the [auth context](Auth-Context) are set and the next ones are not tried.

The guard works on http (express, fastify), GraphQL (including subscriptions), websockets and microservices: see [Transports](Transports).

The strategy options default to `session: false`. Set `session: true` to store the user in the session (typically on a login route):

```ts
// login: stores the user in the session
@UseGuards(new AuthGuard({ strategies: { emailpassword: { session: true } }, required: true }))

// optional authentication: request.user is set when the session has a user
@UseGuards(new AuthGuard({ strategies: {}, fromSession: true }))

// session cookie, or bearer token
@UseGuards(new AuthGuard({ strategies: { jwt: {} }, fromSession: true, required: true }))

// email/password or token on the same route
@UseGuards(new AuthGuard({ strategies: { emailpassword: {}, jwt: {} }, required: true }))
```

Your own strategies and any passport strategy work the same way, see [Strategies](Strategies).

## Auth info

The auth info of each strategy is set in `request.authInfo[strategyName]`. The built-in strategies return the namespace:

```ts
req.authInfo; // { emailpassword: { namespace: 'default' } }
```

## Scopes

See [Scopes](Scopes): `@RequireScopes()`, the granted scopes, and `AuthScopes` to list the scopes of the application.

## Errors

- a strategy error (e.g. the namespace does not exist: `NotFoundException`) is thrown by the guard
- `fromSession` without a session middleware throws `Login sessions require session support`
- a context other than http or GraphQL throws a `NotImplementedException`

## GraphQL

The guard reads `req` and `res` from the GraphQL context (third resolver argument). Return them from the context factory:

```ts
GraphQLModule.forRoot<ApolloDriverConfig>({
    driver: ApolloDriver,
    context: ({ req, res }) => ({ req, res }),
});
```

## Extend the guard

The methods are `protected` or public, so you can override them, e.g. to throw a 401:

```ts
export class UnauthorizedGuard extends AuthGuard {
    async canActivate(context: ExecutionContext) {
        if (!(await super.canActivate(context))) {
            throw new UnauthorizedException();
        }
        return true;
    }
}
```
