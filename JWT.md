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

Use this when the users log in with an identity provider (Auth0, Amazon Cognito, Keycloak, Microsoft Entra ID, Google...), and your API receives the tokens it issues. Your API never sees a password: it checks the token, then finds (or creates) the matching user in your database.

The code of this section runs in the test suite of the library, with a local identity provider ([identity-provider.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/e2e/identity-provider.e2e.spec.ts)).

### How the token is verified

The provider signs its tokens with a private key, and publishes the matching public keys at a URL, as a **JWKS** (JSON Web Key Set). A token says which key signed it (its `kid` header). [jwks-rsa](https://github.com/auth0/node-jwks-rsa) downloads the keys, picks the right one, and caches them; the provider can rotate its keys without any change on your side.

Then three claims are checked:

- `iss` (the **issuer**): the token comes from your tenant of the provider
- `aud` (the **audience**): the token was issued for your API, not for another application
- `exp`: the token is not expired

### 1. Find your values

| Provider           | `jwksUri`                                                                | `issuer`                                           |
| ------------------ | ------------------------------------------------------------------------ | -------------------------------------------------- |
| Auth0              | `https://TENANT.auth0.com/.well-known/jwks.json`                         | `https://TENANT.auth0.com/` (with the final `/`)   |
| Amazon Cognito     | `https://cognito-idp.REGION.amazonaws.com/POOL_ID/.well-known/jwks.json` | `https://cognito-idp.REGION.amazonaws.com/POOL_ID` |
| Keycloak           | `https://HOST/realms/REALM/protocol/openid-connect/certs`                | `https://HOST/realms/REALM`                        |
| Microsoft Entra ID | `https://login.microsoftonline.com/TENANT_ID/discovery/v2.0/keys`        | `https://login.microsoftonline.com/TENANT_ID/v2.0` |
| Google             | `https://www.googleapis.com/oauth2/v3/certs`                             | `https://accounts.google.com`                      |

The reliable source is the discovery document of your provider, `ISSUER/.well-known/openid-configuration`: it has the exact `issuer` and `jwks_uri`. The **audience** is the identifier of your API at the provider (Auth0: the API identifier; Entra ID and Google: the client id of the application).

### 2. A strategy for the tokens of the provider

```bash
npm install jwks-rsa
```

```ts
import { passportJwtSecret } from 'jwks-rsa';

AuthModule.registerStrategies([
    {
        provide: 'IDP_STRATEGY',
        inject: [AuthService],
        useFactory: (authService: AuthService) =>
            new JwtStrategy(authService, {
                name: 'idp', // the name in @Auth()
                namespace: 'idp', // the auth provider that loads the users of these tokens (step 3)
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
]);
```

It is a second `jwt` strategy, named `idp`, so the strategy of your own tokens (the `jwt` module option) keeps working. If your API only accepts the tokens of the provider, put the same options in the `jwt` module option instead.

`namespace: 'idp'` sends all these tokens to the auth provider of the `idp` namespace. It is needed: the `sub` of these tokens is the id of the user **at the provider** (e.g. `auth0|64f1c2...`), not one of your ids, so the auth provider of your own users would not find them. A `namespace` claim in the token is ignored.

### 3. Load your users

The auth provider of the `idp` namespace receives the payload of the token, and returns your user:

```ts
@Injectable()
export class IdentityProviderUsers implements IAuthProvider<User> {
    constructor(private readonly users: UsersService) {}

    getName() {
        return 'idp';
    }

    // payload: the claims of the token (sub, email, scope...)
    async loadUser(payload: Record<string, any>) {
        return await this.users.findOrCreateByExternalId(payload.sub, payload.email);
    }
}
```

```ts
AuthModule.registerAuthProviders([IdentityProviderUsers], [UsersModule]);
```

Store the `sub` of the provider on your user (here `externalId`): it never changes, unlike the email. Return `undefined` to reject a token (e.g. a disabled user).

### 4. Protect the routes

```ts
@Get('orders')
@Auth({ strategies: { idp: {} }, required: true })
@RequireScopes('orders:read') // the scope claim of the token
orders(@CurrentUser() user: User) {}
```

Accept the tokens of the provider and your own tokens: `@Auth({ strategies: { idp: {}, jwt: {} } })`, or put them in the `defaults`.

A token signed by another key, for another audience, of another issuer, expired, or signed with an algorithm that is not in `algorithms` is rejected.

### Without jwks-rsa

`secretOrKeyProvider` is any function that returns the key of a token: `(request, rawToken) => Promise<key>`. For a provider that signs with a shared secret (HS256, e.g. Supabase), use `secretOrKey` with the secret and `algorithms: ['HS256']`.

## Load the user another way

Extend `JwtStrategy` and override `validate(payload)`: it returns `[user, info]`.

---

**Previous:** [Passwords](Encryptor) · **Next:** [Sessions](Sessions)
