# Scopes and roles

A **scope** is a permission: `orders:read`, `orders:write`, `role:admin`... A request gets its scopes from its token, or from your roles, and the routes require them.

## Require scopes

```ts
@Auth()
@Controller('orders')
export class OrderController {
    @Get()
    @RequireScopes('orders:read')
    list() {}

    @Post()
    @RequireScopes('orders:read', 'orders:write') // all of them
    create() {}

    @Delete(':id')
    @RequireAnyScope('orders:admin', 'role:admin') // at least one
    remove() {}
}
```

- A route that requires scopes requires an authenticated request.
- On a class and a method, both are required.
- A granted `orders:*` covers `orders:read`; `*` covers everything.
- A request without the scopes gets a 403 `Insufficient scope` (change it with the `scopeExceptionFactory` option).

## Where the scopes come from

### The token

The `scope` (space separated), `scp` or `scopes` claim of a [token](JWT):

```ts
jwt.signUser(user, { expiresIn: '1h', scope: ['orders:read', 'orders:write'] });
```

The tokens of the identity providers (Auth0, Cognito, Keycloak, Entra ID...) usually have a `scope` or `scp` claim.

### Your roles

The `scopes` module option adds scopes to every authenticated request, e.g. from the roles of the user:

```ts
AuthModule.forRoot({
    scopes: async (auth) => auth.user.roles.map((role: string) => `role:${role}`)
});

@RequireScopes('role:admin')
```

It receives the [auth context](Auth-Context) (`user`, `strategy`, `namespace`...): give different scopes to users and admins, or to API keys and tokens.

Read the scopes of a request with `@CurrentAuth()`: `auth.scopes`.

## List the scopes of the application

The `AuthScopes` service lists the scopes declared in the controllers, resolvers and gateways, when the application starts: the ones **required** by `@RequireScopes` / `@RequireAnyScope`, and the ones **requested** in the `scope` option of strategies (OAuth). Use it for a consent screen, an API key form, or a documentation page:

```ts
@Get('scopes')
@Public()
scopes(@Inject(AuthScopes) scopes: AuthScopes) {
    return { required: scopes.all('required'), requested: scopes.all('requested') };
}
```

`getDeclarations()` also returns where each scope is declared (`OrderController.create`).

---

**Previous:** [Sessions](Sessions) · **Next:** [Strategies](Strategies)
