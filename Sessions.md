# Sessions

## Setup

Add a session middleware, e.g. [express-session](https://github.com/expressjs/session) with a production store:

```ts
// main.ts
import session from 'express-session';

app.use(
    session({
        secret: process.env.SESSION_SECRET,
        resave: false,
        saveUninitialized: false,
        cookie: { httpOnly: true, secure: true, sameSite: 'lax' },
        // store: a redis, mongo... store
    }),
);
```

## How it works

Sessions are native (no passport needed), and use the format of passport (`session.passport.user`), so the sessions created by passport keep working. Change the property with the `sessionKey` option.

- a guard with a strategy option `session: true` stores `user.authSerialize()` in the session on success
- a guard with `fromSession: true` loads the user back with the `session` strategy: `AuthService.loadUser(payload)`, i.e. with the auth provider of `payload.namespace`
- if the user or its provider does not exist anymore, the user is removed from the session and the request is not authenticated
- other errors (database down...) are thrown

Keep `authSerialize()` small: an id and the namespace.

```ts
authSerialize() {
    return { _id: this._id.toString(), namespace: 'admin' };
}
```

## Session fixation

Since passport 0.6, logging in regenerates the session (a new session id), so the data stored before the login is lost. To keep it, set `keepSessionInfo: true`:

```ts
@UseGuards(new AuthGuard({ strategies: { emailpassword: { session: true, keepSessionInfo: true } }, required: true }))
```

## Logout

`sessionLogOut(request)` removes the user from the session and regenerates it. The guard also adds `req.logIn()`, `req.logOut()` and `req.isAuthenticated()`, compatible with passport (callback):

```ts
@Post('logout')
@HttpCode(200)
@UseGuards(new AuthGuard({ strategies: {}, fromSession: true, required: true }))
async logout(@Req() req: Request) {
    await sessionLogOut(req);
    return { success: true };
}
```

## Log in from code

`sessionLogIn(request, user.authSerialize(), { keepSessionInfo })` stores a user in the session, e.g. after a sign up or a magic link.

To change what is stored, implement `authSerialize()` in your users. To change how it is loaded, register your own `session` strategy (see [Strategies](Strategies)).
