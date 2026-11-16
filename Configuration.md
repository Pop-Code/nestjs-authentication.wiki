# Configuration

Every option, in one place. The [API reference](https://pop-code.github.io/nestjs-authentication) has the types.

## AuthModule.forRoot(options)

| Option        | Type                                                   | Description                                                                            |
| ------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| `encryptor`   | `IEncryptor` or a class                                | hashes and checks the passwords, provided as `ENCRYPTOR`. See [Passwords](Encryptor)   |
| `encrypt`     | `{ key, iv }`                                          | the 0.4 aes-256-ctr encryptor (legacy); the `ENCRYPTOR` when `encryptor` is not set    |
| `jwt`         | `JwtStrategyOptions`                                   | enables the `jwt` strategy. See [Tokens (JWT)](JWT) and below                          |
| `defaults`    | `AuthGuardOptions`                                     | what `@Auth()` does. See [Protect routes](Guard#defaults)                              |
| `globalGuard` | `boolean`                                              | protects every route with the `defaults` (`@Public()` opts out). Default `false`       |
| `scopes`      | `(auth: AuthContext) => string[] \| Promise<string[]>` | adds scopes to the authenticated requests, e.g. roles. See [Scopes](Scopes#your-roles) |
| `sessionKey`  | `string`                                               | the session property of the login. Default `passport`                                  |
| `context`     | `boolean`                                              | the global `AuthContextInterceptor` (for `AuthContextService`). Default `true`         |
| `transports`  | `AuthTransport[]`                                      | your own [transports](Transports#your-own-transport)                                   |

`AuthModule.forRootAsync({ imports, inject, useFactory })` takes the same options from a factory, e.g. with the `ConfigService`:

```ts
AuthModule.forRootAsync({
    imports: [ConfigModule],
    inject: [ConfigService],
    useFactory: (config: ConfigService) => ({
        encryptor: new ScryptEncryptor(),
        jwt: { secretOrKey: config.getOrThrow('JWT_SECRET'), algorithms: ['HS256'] },
    }),
});
```

## AuthModule.registerAuthProviders(providers, imports?)

Registers the [auth providers](Auth-Providers) (`IAuthProvider`): class, value or factory providers. `imports`: the modules that provide their dependencies.

## AuthModule.registerStrategies(providers, imports?)

Registers your [strategies](Strategies) (`AuthStrategy`). A strategy with the name of a built-in one replaces it.

## Guard options: `@Auth(options)`, `defaults`

| Option                  | Type                            | Default                    |
| ----------------------- | ------------------------------- | -------------------------- |
| `strategies`            | `{ [name]: strategy options }`  | `{}`                       |
| `fromSession`           | `boolean`                       | `false`                    |
| `required`              | `boolean`                       | `false`                    |
| `exceptionFactory`      | `(context, transport) => Error` | a 403                      |
| `scopeExceptionFactory` | `(context, transport) => Error` | a 403 `Insufficient scope` |
| `transports`            | `AuthTransport[]`               | none                       |

Strategy options: `session` (store the user in the session), `keepSessionInfo`, `scope` (OAuth), and the options of the strategy.

## JwtStrategyOptions

| Option                | Description                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| `secretOrKey`         | the secret (HS256...) or the public key (RS256, ES256...)                                              |
| `secretOrKeyProvider` | returns the key of a token: `(request, rawToken) => Promise<key>`, or jwks-rsa's `passportJwtSecret()` |
| `algorithms`          | the accepted algorithms (recommended)                                                                  |
| `issuer`, `audience`  | the accepted issuer(s) and audience(s)                                                                 |
| `ignoreExpiration`    | accepts the expired tokens. Default `false`                                                            |
| `jwtFromRequest`      | reads the token. Default `ExtractJwt.fromAuthHeaderAsBearerToken()`                                    |
| `jsonWebTokenOptions` | other jsonwebtoken verify options: `clockTolerance`, `maxAge`, `subject`...                            |
| `namespace`           | loads all the users with the auth provider of this namespace (identity providers)                      |
| `name`                | the name of the strategy, for a second jwt strategy. Default `jwt`                                     |

## EmailPasswordAuthProvider options

| Option                           | Default                                       |
| -------------------------------- | --------------------------------------------- |
| `encryptor`                      | required                                      |
| `findById(id)`                   | required                                      |
| `findByEmail(email)`             | required                                      |
| `getId(user)`                    | `user._id ?? user.id`                         |
| `getPasswordHash(user)`          | `user.passwordEncrypted ?? user.passwordHash` |
| `updatePasswordHash(user, hash)` | none                                          |
| `namespace`                      | `default`                                     |

## ScryptEncryptor options

`cost` (`2 ** 16`), `blockSize` (`8`), `parallelization` (`1`), `saltLength` (`16`), `keyLength` (`32`).

## Provided by the module

| Provider               | Description                                                                |
| ---------------------- | -------------------------------------------------------------------------- |
| `AuthService`          | loads and serializes the users with the auth providers                     |
| `AuthContextService`   | the [current user](Auth-Context)                                           |
| `JwtStrategy`          | signs tokens (`signUser()`), when `jwt` is set                             |
| `ENCRYPTOR`            | the encryptor (`@InjectEncryptor()`)                                       |
| `AuthScopes`           | the [scopes](Scopes#list-the-scopes-of-the-application) of the application |
| `AuthStrategyRegistry` | the strategies                                                             |

---

**Previous:** [Testing](Testing) · **Next:** [Upgrading](Upgrading)
