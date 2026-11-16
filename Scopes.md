# Scopes

## Require scopes

```ts
@Auth({ strategies: { jwt: {} } })
@Controller('orders')
export class OrderController {
    @Get()
    @RequireScopes('orders:read')
    list() {}

    @Post()
    @RequireScopes('orders:read', 'orders:write') // all of them
    create() {}

    @Delete(':id')
    @RequireAnyScope('orders:admin', 'admin') // at least one
    remove() {}
}
```

- A route with required scopes requires an authenticated request.
- On a class and a method, both are required.
- A granted scope `orders:*` covers `orders:read`, `*` covers all.
- A request without the scopes gets a 403 `Insufficient scope` (converted for websockets and microservices). Change it with the `scopeExceptionFactory` option of the guard.
- They work with the global guard (no `@UseGuards()`) on controllers, resolvers and gateways, and with `new AuthGuard()`.

## Granted scopes

The scopes of a request are in the [auth context](Auth-Context) (`auth.scopes`). They come from:

- the strategy: the `scope` (space separated), `scp` or `scopes` claim of a [JWT](JWT), the `scopes` of your own strategy result
- the `scopes` option of the module, e.g. the roles of the user:

```ts
AuthModule.forRoot({
    scopes: async (auth) => (auth.user.roles ?? []).map((role: string) => `role:${role}`)
});

@RequireScopes('role:admin')
```

Sign a token with scopes:

```ts
jwtStrategy.sign({ ...user.authSerialize(), scope: 'orders:read orders:write' }, undefined, { expiresIn: '1h' });
```

## List the scopes of the application

`AuthScopes` lists the scopes declared in the controllers, resolvers and gateways when the application starts: the ones **required** by `@RequireScopes` / `@RequireAnyScope`, and the ones **requested** in the `scope` option of the strategies in `@Auth` (e.g. OAuth scopes). Use it to configure an OAuth client, a consent screen or an API key form:

```ts
@Get('scopes')
@Public()
scopes(@Inject(AuthScopes) scopes: AuthScopes) {
    return { required: scopes.all('required'), requested: scopes.all('requested') };
}
```

`getDeclarations()` returns where each scope is declared (`OrderController.create`).
