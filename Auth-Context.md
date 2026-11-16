# The current user

When the guard authenticates a request, it sets its **auth context**:

```ts
interface AuthContext<User> {
    user: User;
    strategy: string; // 'jwt', 'emailpassword', 'session', 'apikey'...
    namespace?: string; // the namespace of the user
    scopes?: string[]; // its scopes
    info?: unknown; // the info of the strategy (e.g. the token payload)
    transport: string; // 'http', 'graphql', 'ws', 'rpc'
}
```

## In controllers, resolvers and gateways

```ts
@Get('me')
@Auth()
me(@CurrentUser() user: User, @CurrentUser('email') email: string, @CurrentAuth() auth: AuthContext<User>) {}
```

They return `undefined` when the request is not authenticated (a `@Public()` route, or one that is not `required`).

## In services

`AuthContextService` returns the auth context of the current request in any service, without request scoped providers:

```ts
@Injectable()
export class OrderService {
    constructor(private readonly auth: AuthContextService<User>) {}

    async create(input: CreateOrder) {
        const user = this.auth.getUserOrFail(); // a 401 if the request is not authenticated
        return await this.orders.insert({ ...input, ownerId: user.id });
    }
}
```

| Method              | Returns                                        |
| ------------------- | ---------------------------------------------- |
| `get()`             | the auth context, or `undefined`               |
| `getUser()`         | the user, or `undefined`                       |
| `getUserOrFail()`   | the user, or throws an `UnauthorizedException` |
| `isAuthenticated()` | `true` if the request is authenticated         |

It works on every transport, and after any `await`: it uses Node's `AsyncLocalStorage`, set by the `AuthContextInterceptor` that the module registers globally. Disable the interceptor with the `context: false` module option (the decorators keep working).

`getAuthContext()` does the same without injection.

## Jobs and scripts

Code that runs outside of a request (a queue job, a cron, a script) can run as a user:

```ts
await runWithAuthContext({ user, strategy: 'job', transport: 'queue' }, () => orderService.create(input));
```

---

**Previous:** [GraphQL, websockets, microservices](Transports) · **Next:** [Testing](Testing)
