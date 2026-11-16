# Upgrading

## From 0.4 to 0.5

0.5 supports NestJS 12, and passport is optional: the `jwt`, `emailpassword` and `session` strategies are native.

### Dependencies

- Node.js **22.12** or later (NestJS 12 is published as ESM only and is loaded with `require(esm)`).
- `@nestjs/common` and `@nestjs/core` 12.
- Remove `@nestjs/passport`, `passport-jwt` and `passport-local` if you only use the built-in strategies.
- To use other passport strategies (OAuth providers, SAML, LDAP...), keep `passport` 0.6 or 0.7 (and `@nestjs/passport` for `PassportStrategy` classes). They keep working by name in the guards, see [Strategies](Strategies). passport 0.5 is affected by a session fixation vulnerability (CVE-2022-25896).

### Users

Your users no longer need the `_id`, `email` and `passwordEncrypted` properties, nor `authSerialize()`.

- `AuthMemoryUserProvider` is now `EmailPasswordAuthProvider` (the old name still works). Its 0.4 constructor `(namespace, userProvider, encryptor)` still works, but the user provider now only receives `findOne({ _id })` or `findOne({ email })`: never the password, nor the other properties of the payload. Prefer the options:

    ```diff
    - new AuthMemoryUserProvider('default', users, encryptor)
    + new EmailPasswordAuthProvider<User>({
    +     encryptor,
    +     findById: (id) => users.findById(id),
    +     findByEmail: (email) => users.findByEmail(email)
    + })
    ```

- The sessions and the tokens store `{ sub, namespace }`, built by the auth provider. `authSerialize()` is still used if your users implement it, and the `_id` of the existing sessions and tokens is still read.
- Sign tokens with `jwtStrategy.signUser(user, { expiresIn })` instead of `sign(user.authSerialize())`.
- `MemoryUser` is now `EmailPasswordUser` (the old name still works).

### Strategies and sessions

- Import `ExtractJwt` from `nestjs-authentication` instead of `passport-jwt` (the passport-jwt extractors still work, they are functions of the request).
- `JwtStrategy` and `EmailPasswordStrategy` are no longer `PassportStrategy` classes and are not registered in passport. Their constructors, `validate()`, `getNamespace()` and `sign()` did not change: subclasses that override them keep working.
- The `jwt` option no longer accepts `passReqToCallback`. `jwtFromRequest` is optional (the bearer token by default).
- `JwtStrategy.sign()` uses jsonwebtoken 9, see its [migration notes](https://github.com/auth0/node-jsonwebtoken/wiki/Migration-Notes:-v8-to-v9) (e.g. RSA keys of at least 2048 bits, no `none` algorithm by default). The secret is optional: it defaults to the `secretOrKey` option.
- `UserSerializer` is removed. The sessions keep the same format (`session.passport.user`): the users stay logged in.
- Logging in regenerates the session (against session fixation): the data stored in the session before the login is lost. Set `keepSessionInfo: true` in the strategy options to keep it.
- `passport.initialize()` is no longer applied. The guard adds `req.logIn()`, `req.logOut()` and `req.isAuthenticated()`. `req.logOut()` requires a callback; or use `sessionLogOut(req)`, see [Sessions](Sessions).
- A session whose user (or auth provider) does not exist anymore is not authenticated, and the user is removed from the session. Other errors of `loadUser()` are thrown (they were ignored).
- `AuthGuard` with `fromSession: true` throws when there is no session middleware (it ignored the session silently): add a session middleware (see [Sessions](Sessions)), or remove `fromSession`.

### Guard

- `AuthModule` also registers `AuthGuard` as a global guard. It only acts on the routes with `@Auth()`, `@Public()` or `@RequireScopes()`, so the routes protected with `@UseGuards(new AuthGuard(...))` work as before. You can move them to the decorators (see [Guard](Guard)).
- `request.authInfo` is an object keyed by strategy name (it was an array with string keys, which serialized as `[]`).
- `AuthGuard.getRequestReponse()` (typo) is renamed `getRequestResponse()`.
- `AuthGuard.scopes` is deprecated: use the `AuthScopes` service (see [Scopes](Scopes)).

### Other changes

- `forRootAsync()` imports its `imports`: providers injected with `inject` can come from them.
- `AuthService.loadUser()` is typed `Promise<U | undefined>`.
- `new Encryptor()` throws if the key is not 32 bytes or the iv is not 16 bytes.

### Encryptor

Inject `ENCRYPTOR` instead of `Encryptor` in your auth providers, so you can switch to another encryptor later with the `encryptor` option, e.g. to migrate the passwords to scrypt (see [Encryptor](Encryptor)):

```diff
 {
     provide: 'USER_AUTH_PROVIDER',
-    inject: [Encryptor],
-    useFactory: (encryptor: Encryptor) => new AuthMemoryUserProvider('default', users, encryptor)
+    inject: [ENCRYPTOR],
+    useFactory: (encryptor: IEncryptor) => new EmailPasswordAuthProvider({ encryptor, findById, findByEmail })
 }
```

`Encryptor` is still provided when `encrypt` is set.

---

**Previous:** [Configuration](Configuration) · **Next:** [Home](Home)
