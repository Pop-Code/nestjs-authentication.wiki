# Upgrading

## From 0.5 to the next version

passport is optional: the `jwt`, `emailpassword` and `session` strategies are native. Most applications only change their dependencies and imports.

- Remove `@nestjs/passport`, `passport-jwt` and `passport-local` if you only used the built-in strategies. Keep `passport` (and `@nestjs/passport`) for the other passport strategies: they keep working by name in the guards.
- Import `ExtractJwt` from `nestjs-authentication` instead of `passport-jwt` (the passport-jwt extractors still work, they are functions of the request).
- `JwtStrategy` and `EmailPasswordStrategy` are no longer `PassportStrategy` classes. Their constructors, `validate()`, `getNamespace()` and `sign()` did not change: subclasses that override them keep working. They are not registered in passport anymore.
- `UserSerializer` is removed. The sessions keep the same format (`session.passport.user`): the users stay logged in.
- `passport.initialize()` is no longer applied. The guard adds `req.logIn()`, `req.logOut()` and `req.isAuthenticated()`. If a middleware of yours needs passport on every request, apply `passport.initialize()` yourself.
- The `AuthGuard` is also registered as a global guard. It only acts on the routes with `@Auth()`, `@Public()` or `@RequireScopes()`, so the routes protected with `@UseGuards(new AuthGuard(...))` work as before. You can move them to the decorators (see [Guard](Guard)).
- `AuthGuard.scopes` is deprecated: use the `AuthScopes` service (see [Scopes](Scopes)).

## From 0.4 to 0.5

0.5 supports NestJS 10 to 12 and passport 0.6 and 0.7.

### Requirements

- Node.js **22.12** or later (NestJS 12 is published as ESM only and is loaded with `require(esm)`).
- `@nestjs/common`, `@nestjs/core` and `@nestjs/passport` 10, 11 or 12.
- `passport` 0.6 or 0.7: `npm install passport@0.7`. passport 0.5 is affected by a session fixation vulnerability (CVE-2022-25896).

### passport 0.6+

- Logging in regenerates the session: the data stored in the session before the login is lost. Set `keepSessionInfo: true` in the strategy options to keep it.
- `req.logOut()` / `req.logout()` require a callback:

    ```ts
    await new Promise<void>((resolve, reject) => req.logOut((err) => (err ? reject(err) : resolve())));
    ```

### Changes

- `AuthGuard` with `fromSession: true` throws when there is no session middleware (it ignored the session silently): add `express-session`, or remove `fromSession`.
- A session whose user (or auth provider) does not exist anymore is not authenticated, and the user is removed from the session. Other errors of `loadUser()` are thrown (they were ignored). `UserSerializer.deserializeUser()` no longer returns `'pass'`.
- `forRootAsync()` imports its `imports`: providers injected with `inject` can come from them.
- `request.authInfo` is an object keyed by strategy name (it was an array with string keys, which serialized as `[]`).
- The `jwt` option no longer accepts `passReqToCallback`.
- `JwtStrategy.sign()` uses jsonwebtoken 9, see its [migration notes](https://github.com/auth0/node-jsonwebtoken/wiki/Migration-Notes:-v8-to-v9) (e.g. RSA keys of at least 2048 bits, no `none` algorithm by default). The secret is optional: it defaults to the `secretOrKey` option.
- `AuthService.loadUser()` is typed `Promise<U | undefined>`.
- `new Encryptor()` throws if the key is not 32 bytes or the iv is not 16 bytes.
- `AuthGuard.getRequestReponse()` (typo) is renamed `getRequestResponse()`.

### Encryptor

Inject `ENCRYPTOR` instead of `Encryptor` in your auth providers, so you can switch to another encryptor later with the `encryptor` option (see [Encryptor](Encryptor)):

```diff
 {
     provide: 'USER_AUTH_PROVIDER',
-    inject: [Encryptor],
-    useFactory: (encryptor: Encryptor) => new AuthMemoryUserProvider('default', users, encryptor)
+    inject: [ENCRYPTOR],
+    useFactory: (encryptor: IEncryptor) => new AuthMemoryUserProvider('default', users, encryptor)
 }
```

`Encryptor` is still provided when `encrypt` is set.
