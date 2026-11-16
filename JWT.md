# Tokens (JWT)

A JSON Web Token is a signed string that a client sends with each request, in the `Authorization: Bearer <token>` header. This page shows how to issue tokens on login and verify them.

To accept the tokens of Auth0, Cognito, Keycloak, Entra ID or Google instead, see [Identity providers](Identity-Providers).

The code runs in [tokens.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/tokens.e2e.spec.ts).

## 1. Enable the jwt strategy

```ts
// app.module.ts
import { AuthModule } from 'nestjs-authentication';

AuthModule.forRoot({
    jwt: {
        secretOrKey: process.env.JWT_SECRET, // a long random secret: openssl rand -base64 48
        algorithms: ['HS256'], // only accept the algorithm you sign with
    },
});
```

The strategy is named `jwt`: use it in `@Auth({ strategies: { jwt: {} } })`, or in the `defaults` of the module.

## 2. Issue a token on login

```ts
// auth.controller.ts
import { Controller, Get, Post } from '@nestjs/common';
import { Auth, AuthContext, CurrentAuth, CurrentUser, JwtStrategy } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('auth')
export class AuthController {
    constructor(private readonly jwt: JwtStrategy<User>) {}

    @Post('login')
    @Auth({ strategies: { emailpassword: {} } })
    login(@CurrentUser() user: User) {
        return {
            token: this.jwt.signUser(user, {
                expiresIn: '1h',
                scope: ['orders:read'],
                claims: { email: user.email },
            }),
        };
    }

    @Get('me')
    @Auth({ strategies: { jwt: {} }, required: true })
    me(@CurrentAuth() auth: AuthContext<User>) {
        return { id: auth.user.id, scopes: auth.scopes };
    }
}
```

The token contains:

```json
{
    "sub": "0b6c...",
    "namespace": "default",
    "scope": "orders:read",
    "email": "john@example.com",
    "iat": 1700000000,
    "exp": 1700003600
}
```

| `signUser()` option                  | Description                                                                                                                    |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `expiresIn`                          | the lifetime: `'1h'`, `'7d'`, or seconds. Always set it                                                                        |
| `scope`                              | the [scopes](Scopes) of the token: an array or a space separated string                                                        |
| `claims`                             | other claims to put in the token                                                                                               |
| `namespace`                          | the namespace of the user (see [Users](Auth-Providers#users-and-admins-namespaces)). Default `default`                         |
| `issuer`, `audience`, `algorithm`... | the [jsonwebtoken sign options](https://github.com/auth0/node-jsonwebtoken#jwtsignpayload-secretorprivatekey-options-callback) |

The token is signed, not encrypted: anyone can read its content. Never put a secret in it.

On each request, the strategy verifies the signature and the expiration, then loads the user with `findById(sub)`. A user deleted since the token was issued is rejected.

## Check the issuer and the audience

When several applications share a secret or a key, also check who issued the token, and for which API:

```ts
// app.module.ts
import { AuthModule } from 'nestjs-authentication';

AuthModule.forRoot({
    jwt: {
        secretOrKey: process.env.JWT_SECRET,
        algorithms: ['HS256'],
        issuer: 'https://api.example.com',
        audience: 'my-api',
    },
});
```

Then sign the tokens with the same values, else they are rejected. In the `login()` of the `AuthController` above:

```ts
return { token: this.jwt.signUser(user, { expiresIn: '1h', issuer: 'https://api.example.com', audience: 'my-api' }) };
```

Other checks go in `jsonWebTokenOptions`: `{ clockTolerance: 30, maxAge: '1d', subject: '...' }`.

## Read the token from a cookie or the query

The token is read from the `Authorization: Bearer` header. To also read a cookie:

```ts
// app.module.ts
import { AuthModule, ExtractJwt } from 'nestjs-authentication';

AuthModule.forRoot({
    jwt: {
        secretOrKey: process.env.JWT_SECRET,
        algorithms: ['HS256'],
        jwtFromRequest: ExtractJwt.fromExtractors([
            ExtractJwt.fromAuthHeaderAsBearerToken(),
            ExtractJwt.fromCookie('token'),
        ]),
    },
});
```

| Extractor                               | Reads                                                   |
| --------------------------------------- | ------------------------------------------------------- |
| `fromAuthHeaderAsBearerToken()`         | `Authorization: Bearer <token>` (the default)           |
| `fromAuthHeaderWithScheme('JWT')`       | `Authorization: JWT <token>`                            |
| `fromHeader('x-token')`                 | a header                                                |
| `fromCookie('token')`                   | a cookie                                                |
| `fromUrlQueryParameter('access_token')` | `?access_token=<token>` (e.g. a WebSocket of a browser) |
| `fromBodyField('token')`                | a field of the body                                     |
| `fromExtractors([...])`                 | the first one that finds a token                        |

## Common problems

| Symptom                                          | Cause                                                                                                         |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| every token is rejected                          | the secret differs between signing and verifying, or `algorithms` does not contain the algorithm used to sign |
| tokens rejected after adding `issuer`/`audience` | the tokens are not signed with the same `issuer` / `audience`                                                 |
| a token works, then fails                        | it expired (`expiresIn`), or its user was deleted                                                             |

---

**Previous:** [Passwords](Encryptor) · **Next:** [Identity providers](Identity-Providers)
