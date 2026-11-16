# Identity providers

Use this page when your users log in with an identity provider (Auth0, Amazon Cognito, Keycloak, Microsoft Entra ID, Google...), and your API receives the tokens it issues. Your API never sees a password: it verifies the token, then finds (or creates) the matching user in your database.

The code runs with a local identity provider in [identity-providers.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/identity-providers.e2e.spec.ts).

## How the token is verified

The provider signs its tokens with a private key, and publishes the matching public keys at a URL, as a **JWKS** (JSON Web Key Set). The header of a token says which key signed it (its `kid`). The [jwks-rsa](https://github.com/auth0/node-jwks-rsa) library downloads the keys, picks the right one, and caches them: when the provider rotates its keys, nothing changes on your side.

Then three claims are checked:

| Claim | Checked against | Why                                                            |
| ----- | --------------- | -------------------------------------------------------------- |
| `iss` | `issuer`        | the token comes from your tenant at the provider               |
| `aud` | `audience`      | the token was issued for your API, not for another application |
| `exp` |                 | the token is not expired                                       |

## 1. Find your values

| Provider           | `jwksUri`                                                                | `issuer`                                           |
| ------------------ | ------------------------------------------------------------------------ | -------------------------------------------------- |
| Auth0              | `https://TENANT.auth0.com/.well-known/jwks.json`                         | `https://TENANT.auth0.com/` (with the final `/`)   |
| Amazon Cognito     | `https://cognito-idp.REGION.amazonaws.com/POOL_ID/.well-known/jwks.json` | `https://cognito-idp.REGION.amazonaws.com/POOL_ID` |
| Keycloak           | `https://HOST/realms/REALM/protocol/openid-connect/certs`                | `https://HOST/realms/REALM`                        |
| Microsoft Entra ID | `https://login.microsoftonline.com/TENANT_ID/discovery/v2.0/keys`        | `https://login.microsoftonline.com/TENANT_ID/v2.0` |
| Google             | `https://www.googleapis.com/oauth2/v3/certs`                             | `https://accounts.google.com`                      |

The reliable source is the discovery document of your provider: open `ISSUER/.well-known/openid-configuration`, it has the exact `issuer` and `jwks_uri`.

The **audience** is the identifier of your API at the provider: the API identifier in Auth0, the client id of the application in Entra ID and Google.

## 2. Add a strategy for these tokens

```bash
npm install jwks-rsa
```

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { passportJwtSecret } from 'jwks-rsa';
import { AuthModule, AuthService, JwtStrategy } from 'nestjs-authentication';

@Module({
    imports: [
        AuthModule.forRoot({}),
        AuthModule.registerStrategies([
            {
                provide: 'IDP_STRATEGY',
                inject: [AuthService],
                useFactory: (authService: AuthService) =>
                    new JwtStrategy(authService, {
                        name: 'idp', // the name to use in @Auth()
                        namespace: 'idp', // the auth provider of these users (step 3)
                        secretOrKeyProvider: passportJwtSecret({
                            jwksUri: 'https://my-tenant.auth0.com/.well-known/jwks.json',
                            cache: true,
                            rateLimit: true,
                        }),
                        algorithms: ['RS256'],
                        issuer: 'https://my-tenant.auth0.com/',
                        audience: 'https://api.example.com',
                    }),
            },
        ]),
        // + the auth provider of step 3
    ],
})
export class AppModule {}
```

- `name: 'idp'`: it is a second jwt strategy, so your own tokens (the `jwt` module option) keep working next to it. If your API only accepts the tokens of the provider, you can put these options in the `jwt` module option instead, and skip `name`.
- `namespace: 'idp'`: the `sub` of these tokens is the id of the user **at the provider** (e.g. `auth0|64f1c2...`), not one of your ids. All these tokens are given to the auth provider of the `idp` namespace, which knows how to find your user from it. A `namespace` claim in the token is ignored, so a token cannot choose another auth provider.

## 3. Load your users

The auth provider of the `idp` namespace receives the payload of the token, and returns your user:

```ts
// identity-provider.users.ts
import { Injectable } from '@nestjs/common';
import { IAuthProvider } from 'nestjs-authentication';

import { User } from './users/user';
import { UsersService } from './users/users.service';

@Injectable()
export class IdentityProviderUsers implements IAuthProvider<User> {
    constructor(private readonly users: UsersService) {}

    getName() {
        return 'idp'; // the namespace of the strategy
    }

    // payload: the claims of the verified token (sub, email, scope...)
    async loadUser(payload: Record<string, any>) {
        return await this.users.findOrCreateByExternalId(payload.sub, payload.email);
    }
}
```

```ts
// app.module.ts, in the imports
AuthModule.registerAuthProviders([IdentityProviderUsers], [UsersModule]),
```

The users service finds the user of a `sub`, or creates it on its first request. The users have an `externalId`, the id of the user at the provider:

```ts
// users/users.service.ts
import { Injectable } from '@nestjs/common';
import { randomUUID } from 'crypto';

export class User {
    constructor(
        public id: string,
        public externalId: string, // the sub of the identity provider
        public email?: string,
    ) {}
}

@Injectable()
export class UsersService {
    private readonly users = new Map<string, User>(); // your database

    async findOrCreateByExternalId(externalId: string, email?: string): Promise<User> {
        const existing = [...this.users.values()].find((user) => user.externalId === externalId);
        if (existing !== undefined) {
            return existing;
        }
        const user = new User(randomUUID(), externalId, email);
        this.users.set(user.id, user);
        return user;
    }
}
```

- Store the `sub` of the provider on your user (here `externalId`): it never changes, unlike the email.
- Return `undefined` to reject a token, e.g. for a disabled user.
- Creating the user on its first request ("just in time") means you do not need a sign up page.

## 4. Protect the routes

```ts
// orders.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Auth, CurrentUser, RequireScopes } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('orders')
export class OrdersController {
    @Get()
    @Auth({ strategies: { idp: {} }, required: true })
    @RequireScopes('orders:read') // the scope claim of the token
    orders(@CurrentUser() user: User) {
        return { owner: user.id };
    }
}
```

To accept the tokens of the provider **and** your own tokens: `@Auth({ strategies: { idp: {}, jwt: {} } })`.

The client gets the token from the provider (with its SDK: `auth0-spa-js`, `amazon-cognito-identity-js`, `@azure/msal-browser`...) and sends it as usual:

```bash
curl localhost:3000/orders -H "authorization: Bearer $TOKEN_FROM_THE_PROVIDER"
```

## Rejected tokens

A token is rejected (401 with `exceptionFactory: unauthorized()`, else 403) when it is:

- signed by another key, or by a key the JWKS does not have
- issued for another `audience`, or by another `issuer`
- expired
- signed with an algorithm that is not in `algorithms` (e.g. a HS256 token when you accept RS256)

## Without jwks-rsa

`secretOrKeyProvider` can be any function that returns the key of a token: `(request, rawToken) => Promise<key>`. For a provider that signs with a shared secret (HS256, like Supabase), use `secretOrKey` with this secret and `algorithms: ['HS256']`.

---

**Previous:** [Tokens (JWT)](JWT) · **Next:** [Sessions](Sessions)
