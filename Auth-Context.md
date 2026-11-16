# Auth context

When the guard authenticates a request, it sets an **auth context**:

```ts
interface AuthContext<User> {
    user: User;
    strategy: string; // 'jwt', 'emailpassword', ... or 'session'
    namespace?: string; // the namespace of the auth provider
    info?: unknown; // the auth info of the strategy
    transport: string; // 'http', 'graphql', 'ws', 'rpc'
}
```

## In controllers, resolvers and gateways

```ts
@Get('me')
@UseGuards(new AuthGuard({ strategies: { jwt: {} }, required: true }))
me(@CurrentUser() user: User, @CurrentUser('email') email: string, @CurrentAuth() auth: AuthContext<User>) {}
```

The decorators work on every [transport](Transports). They return `undefined` when the request is not authenticated (a guard that is not `required`).

## In services

`AuthContextService` returns the auth context of the current request anywhere, without request scoped providers:

```ts
@Injectable()
export class OrderService {
    constructor(private readonly auth: AuthContextService<User>) {}

    async create(input: CreateOrder) {
        const user = this.auth.getUserOrFail(); // UnauthorizedException if not authenticated
        return await this.orders.insert({ ...input, ownerId: user._id });
    }
}
```

| Method              | Returns                                        |
| ------------------- | ---------------------------------------------- |
| `get()`             | the auth context, or `undefined`               |
| `getUser()`         | the user, or `undefined`                       |
| `getUserOrFail()`   | the user, or throws an `UnauthorizedException` |
| `isAuthenticated()` | `true` if the request is authenticated         |

It uses Node's `AsyncLocalStorage`: the `AuthContextInterceptor`, registered globally by the module, runs each handler in its auth context. Disable it with `AuthModule.forRoot({ context: false })` (the decorators keep working).

NestJS < 12 does not apply the global interceptors to the websocket gateways. `@Auth()`, `@Public()` and `@RequireScopes()` add the interceptor (and the guard) to the route themselves; a gateway protected with `@UseGuards(new AuthGuard(...))` needs `@UseInterceptors(AuthContextInterceptor)` for the `AuthContextService`.

The functions `getAuthContext()` and `runWithAuthContext()` do the same without injection.

## Jobs and tests

Run code as a user with `runWithAuthContext()`, e.g. a queue job or a unit test of a service:

```ts
await runWithAuthContext({ user, strategy: 'job', transport: 'queue' }, () => orderService.create(input));
```
