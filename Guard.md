# Guard

`AuthGuard` authenticates the request with passport strategies. Create one per route or controller:

```ts
@UseGuards(new AuthGuard({ strategies: { jwt: {} }, fromSession: true, required: true }))
```

## Options

| Option        | Description                                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `strategies`  | the passport strategies to try, in order, with their [authenticate options](https://www.passportjs.org/concepts/authentication/middleware/) |
| `fromSession` | restores the user from the session first (requires a session middleware, see [Sessions](Sessions))                                          |
| `required`    | `true`: rejects the requests that are not authenticated (403). `false` (default): they go through without a user                            |

The first strategy that authenticates the request wins: `request.user` and the [auth context](Auth-Context) are set and the next ones are not tried.

The guard works on http (express, fastify), GraphQL (including subscriptions), websockets and microservices: see [Transports](Transports).

The strategy options default to `authInfo: true` and `session: false`. Set `session: true` to store the user in the session (typically on a login route):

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

Any passport strategy registered in passport works, e.g. a `@nestjs/passport` `PassportStrategy(GoogleStrategy, 'google')`.

## Auth info

The auth info of each strategy is set in `request.authInfo[strategyName]`. The built-in strategies return the namespace:

```ts
req.authInfo; // { emailpassword: { namespace: 'default' } }
```

## Scopes

The `scope` options of all the guards are collected in `AuthGuard.scopes`, to list the scopes used by the application (e.g. to configure an OAuth client):

```ts
new AuthGuard({ strategies: { google: { scope: 'email profile' } } });
[...AuthGuard.scopes.keys()]; // ['email', 'profile']
```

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
