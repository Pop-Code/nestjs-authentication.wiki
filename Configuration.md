# Configuration

Every option and every decorator, in one place. The [API reference](https://pop-code.github.io/nestjs-authentication) has the complete types.

## AuthModule.forRoot(options)

```ts
// app.module.ts
import { AuthModule, ScryptEncryptor, unauthorized } from 'nestjs-authentication';

AuthModule.forRoot({
    encryptor: new ScryptEncryptor(),
    jwt: { secretOrKey: process.env.JWT_SECRET, algorithms: ['HS256'] },
    defaults: { strategies: { jwt: {} }, required: true, exceptionFactory: unauthorized() },
});
```

| Option        | Type                                                   | Description                                                                                                                                              |
| ------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `encryptor`   | `IEncryptor`, or a class                               | hashes and checks the passwords; injected with `@InjectEncryptor()`. See [Passwords](Encryptor)                                                          |
| `jwt`         | `JwtStrategyOptions`                                   | enables the `jwt` strategy, see below and [Tokens (JWT)](JWT)                                                                                            |
| `defaults`    | guard options                                          | what `@Auth()` does without options, see below and [Protect routes](Guard#1-say-what-auth-does)                                                          |
| `globalGuard` | `boolean`                                              | protects every route with the `defaults`; `@Public()` opts out. Default `false`                                                                          |
| `scopes`      | `(auth: AuthContext) => string[] \| Promise<string[]>` | adds scopes to the authenticated requests, e.g. from roles. See [Scopes](Scopes#scopes-from-the-roles-of-the-user)                                       |
| `sessionKey`  | `string`                                               | the session property that holds the user. Default `passport`. See [Sessions](Sessions)                                                                   |
| `context`     | `boolean`                                              | the interceptor behind `AuthContextService`. Default `true`. See [The current user](Auth-Context)                                                        |
| `encrypt`     | `{ key, iv }`                                          | the aes-256-ctr `Encryptor`, only to read old hashes. See [Passwords](Encryptor#migrate-the-stored-passwords)                                            |
| `transports`  | `AuthTransport[]`                                      | reads the request of another kind of execution context ([API reference](https://pop-code.github.io/nestjs-authentication/interfaces/AuthTransport.html)) |

### With a configuration service

`forRootAsync()` takes the same options from a factory:

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AuthModule, ScryptEncryptor } from 'nestjs-authentication';

@Module({
    imports: [
        AuthModule.forRootAsync({
            imports: [ConfigModule],
            inject: [ConfigService],
            useFactory: (config: ConfigService) => ({
                encryptor: new ScryptEncryptor(),
                jwt: { secretOrKey: config.getOrThrow('JWT_SECRET'), algorithms: ['HS256'] },
            }),
        }),
    ],
})
export class AppModule {}
```

## AuthModule.registerAuthProviders(providers, imports?)

Registers the auth providers: NestJS providers (class, value or factory) of `IAuthProvider`, e.g. `EmailPasswordAuthProvider`. `imports`: the modules that provide their dependencies. See [Users](Auth-Providers).

## AuthModule.registerStrategies(providers, imports?)

Registers your strategies: NestJS providers of `AuthStrategy`. A strategy with the name of a built-in one replaces it. See [Custom strategies](Custom-Strategies).

## Guard options

The options of `@Auth(options)`, of the `defaults`, and of `new AuthGuard(options)`.

| Option                  | Type                            | Default                    | Description                                                   |
| ----------------------- | ------------------------------- | -------------------------- | ------------------------------------------------------------- |
| `strategies`            | `{ [name]: strategy options }`  | `{}`                       | the strategies to try, in order                               |
| `fromSession`           | `boolean`                       | `false`                    | tries the user of the session first                           |
| `required`              | `boolean`                       | `false`                    | rejects the requests that are not authenticated               |
| `exceptionFactory`      | `(context, transport) => Error` | a 403                      | the error of a rejected request; `unauthorized()` gives a 401 |
| `scopeExceptionFactory` | `(context, transport) => Error` | a 403 `Insufficient scope` | the error when the scopes are missing                         |

Strategy options, in `strategies: { name: { ... } }`:

| Option            | Description                                                        |
| ----------------- | ------------------------------------------------------------------ |
| `session`         | stores the user in the session when this strategy authenticates it |
| `keepSessionInfo` | keeps the data of the session on login                             |
| `scope`           | the scopes requested from an OAuth provider (passport)             |
| other             | given to the strategy (e.g. the options of a passport strategy)    |

## Decorators

| Decorator                 | On                      | Description                                            |
| ------------------------- | ----------------------- | ------------------------------------------------------ |
| `@Auth(options?)`         | a class, a method       | authenticates the route. See [Protect routes](Guard)   |
| `@Public()`               | a class, a method       | authenticates if possible, never rejects               |
| `@RequireScopes(...)`     | a class, a method       | requires all the scopes. See [Scopes](Scopes)          |
| `@RequireAnyScope(...)`   | a class, a method       | requires one of the scopes                             |
| `@CurrentUser(property?)` | a parameter             | the user, or one of its properties                     |
| `@CurrentAuth()`          | a parameter             | the auth context. See [The current user](Auth-Context) |
| `@InjectEncryptor()`      | a constructor parameter | the encryptor                                          |

## JwtStrategyOptions

| Option                | Description                                                                                                |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| `secretOrKey`         | the secret (HS256...) or the public key (RS256, ES256...)                                                  |
| `secretOrKeyProvider` | returns the key of a token: `(request, rawToken) => Promise<key>`, or `passportJwtSecret()` of jwks-rsa    |
| `algorithms`          | the accepted algorithms (recommended)                                                                      |
| `issuer`, `audience`  | the accepted issuer(s) and audience(s)                                                                     |
| `ignoreExpiration`    | accepts the expired tokens. Default `false`                                                                |
| `jwtFromRequest`      | reads the token. Default `ExtractJwt.fromAuthHeaderAsBearerToken()`                                        |
| `jsonWebTokenOptions` | other jsonwebtoken verify options: `clockTolerance`, `maxAge`, `subject`...                                |
| `namespace`           | loads all the users with the auth provider of this namespace. See [Identity providers](Identity-Providers) |
| `name`                | the name of the strategy, for a second jwt strategy. Default `jwt`                                         |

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

## MemoryUserProvider options

| Option                        | Default                                                          |
| ----------------------------- | ---------------------------------------------------------------- |
| `getId(user)`                 | `user._id ?? user.id`                                            |
| `getEmail(user)`              | `user.email`                                                     |
| `setPasswordHash(user, hash)` | sets `passwordHash` if the user has it, else `passwordEncrypted` |

## ScryptEncryptor options

`cost` (`2 ** 16`), `blockSize` (`8`), `parallelization` (`1`), `saltLength` (`16`), `keyLength` (`32`).

## Provided by the module

Inject them anywhere: the `AuthModule` is global.

| Provider               | Description                                                                |
| ---------------------- | -------------------------------------------------------------------------- |
| `AuthService`          | loads and serializes the users with the auth providers                     |
| `AuthContextService`   | the [current user](Auth-Context)                                           |
| `JwtStrategy`          | signs tokens (`signUser()`), when `jwt` is set                             |
| `ENCRYPTOR`            | the encryptor (`@InjectEncryptor()`)                                       |
| `AuthScopes`           | the [scopes](Scopes#list-the-scopes-of-the-application) of the application |
| `AuthStrategyRegistry` | the registered strategies                                                  |

## Functions

| Function                                   | Description                                                     |
| ------------------------------------------ | --------------------------------------------------------------- |
| `unauthorized({ challenge?, message? })`   | an `exceptionFactory` that returns a 401                        |
| `forbidden`                                | the default `exceptionFactory`: a 403                           |
| `toTransportException(error, transport)`   | converts an http exception for WebSockets and microservices     |
| `sessionLogIn(request, payload, options?)` | stores a user in the session. See [Sessions](Sessions)          |
| `sessionLogOut(request, options?)`         | removes the user from the session                               |
| `runWithAuthContext(auth, fn)`             | runs a function as a user. See [The current user](Auth-Context) |
| `getAuthContext()`                         | the auth context of the current request, without injection      |

---

**Previous:** [Testing](Testing) · **Next:** [Home](Home)
