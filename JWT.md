# Tokens (JWT)

The `jwt` strategy verifies JSON web tokens with [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken), and loads their user with the [auth provider](Auth-Providers) of their namespace. Enable it with the `jwt` option:

```ts
AuthModule.forRoot({
    jwt: {
        secretOrKey: process.env.JWT_SECRET,
        algorithms: ['HS256'], // recommended: only accept the algorithm you sign with
    },
});
```

```ts
@Get('orders')
@Auth({ strategies: { jwt: {} }, required: true })
orders(@CurrentUser() user: User) {}
```

An invalid or expired token, or a token whose user does not exist anymore, fails the authentication: a 403 when `required` (a 401 with `exceptionFactory: unauthorized()`, see [Protect routes](Guard#errors)).

## Issue tokens

Inject the `JwtStrategy` and sign a token for a user:

```ts
@Controller('auth')
export class AuthController {
    constructor(private readonly jwt: JwtStrategy<User>) {}

    @Post('login')
    @Auth({ strategies: { emailpassword: {} }, required: true })
    login(@CurrentUser() user: User) {
        return { token: this.jwt.signUser(user, { expiresIn: '1h', scope: ['orders:read'] }) };
    }
}
```

`signUser(user, options)` signs `{ sub, namespace }` (see [Users](Auth-Providers)) with:

| Option                                            | Description                                                                                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `expiresIn`, `audience`, `issuer`, `algorithm`... | the [jsonwebtoken sign options](https://github.com/auth0/node-jsonwebtoken#jwtsignpayload-secretorprivatekey-options-callback) |
| `scope`                                           | the [scopes](Scopes) of the token: a string or an array                                                                        |
| `namespace`                                       | the namespace of the user. Default `default`                                                                                   |
| `claims`                                          | other claims: `{ tenant: 't1' }`                                                                                               |
| `secretOrPrivateKey`                              | the signing key. Default: the `secretOrKey` option                                                                             |

`sign(payload, secret?, options?)` signs any payload.

## Read the token

By default the token is read from the `Authorization: Bearer <token>` header. Change it with `jwtFromRequest`:

```ts
import { ExtractJwt } from 'nestjs-authentication';

jwt: {
    secretOrKey: process.env.JWT_SECRET,
    jwtFromRequest: ExtractJwt.fromExtractors([ExtractJwt.fromAuthHeaderAsBearerToken(), ExtractJwt.fromCookie('token')])
}
```

`ExtractJwt` has `fromAuthHeaderAsBearerToken()`, `fromAuthHeaderWithScheme(scheme)`, `fromHeader(name)`, `fromCookie(name)`, `fromUrlQueryParameter(name)`, `fromBodyField(name)` and `fromExtractors([...])` (the API of passport-jwt, whose extractors also work).

## Verify the claims

```ts
jwt: {
    secretOrKey: process.env.JWT_SECRET,
    algorithms: ['HS256'],
    issuer: 'https://api.example.com',
    audience: 'my-api',
    jsonWebTokenOptions: { clockTolerance: 30, maxAge: '1d' } // other jsonwebtoken verify options
}
```

## Identity providers (JWKS)

To accept the tokens of Auth0, Amazon Cognito, Keycloak, Microsoft Entra ID, Google, Clerk, Supabase..., verify them with the public keys the provider publishes (a JWKS). [jwks-rsa](https://github.com/auth0/node-jwks-rsa) fetches and caches them:

```bash
npm install jwks-rsa
```

```ts
import { passportJwtSecret } from 'jwks-rsa';

AuthModule.forRoot({
    jwt: {
        secretOrKeyProvider: passportJwtSecret({
            jwksUri: 'https://my-tenant.eu.auth0.com/.well-known/jwks.json',
            cache: true,
            rateLimit: true,
        }),
        algorithms: ['RS256'],
        issuer: 'https://my-tenant.eu.auth0.com/',
        audience: 'https://api.example.com',
    },
});
```

The `sub` of these tokens is the id of the user at the provider: write an [auth provider](Auth-Providers#other-users-your-own-auth-provider) whose `loadUser({ sub })` finds (or creates) your user. `secretOrKeyProvider` can also be your own function: `(request, rawToken) => Promise<key>`.

## Load the user another way

Extend `JwtStrategy` and override `validate(payload)`: it returns `[user, info]`.

---

**Previous:** [Passwords](Encryptor) · **Next:** [Sessions](Sessions)
