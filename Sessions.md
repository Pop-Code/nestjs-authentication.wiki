# Sessions

A web application logs its users in once, and recognizes them with a cookie on the next requests. The library stores the user in the session of your HTTP adapter (no passport needed). These setups are tested: express with express-session, fastify with @fastify/session or @fastify/secure-session ([sessions.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/e2e/sessions.e2e.spec.ts)).

## Setup

### express

```bash
npm install express-session
```

```ts
// main.ts
import session from 'express-session';

const app = await NestFactory.create(AppModule);
app.use(
    session({
        secret: process.env.SESSION_SECRET,
        resave: false,
        saveUninitialized: false,
        cookie: { httpOnly: true, secure: true, sameSite: 'lax' },
        // store: a Redis or database store in production (the default store is in memory)
    }),
);
```

### fastify, with a session store

[@fastify/session](https://github.com/fastify/session) keeps the sessions in a store (memory by default, Redis... in production), like express-session:

```bash
npm install @fastify/cookie @fastify/session
```

```ts
// main.ts
import fastifyCookie from '@fastify/cookie';
import fastifySession from '@fastify/session';

const app = await NestFactory.create<NestFastifyApplication>(AppModule, new FastifyAdapter());
await app.register(fastifyCookie);
await app.register(fastifySession, {
    secret: process.env.SESSION_SECRET, // at least 32 characters
    cookie: { httpOnly: true, secure: true, sameSite: 'lax' },
    // store: a Redis or database store in production
});
```

### fastify, in an encrypted cookie

[@fastify/secure-session](https://github.com/fastify/fastify-secure-session) keeps the whole session in an encrypted cookie: no store to run. Keep the session small (the user is stored as `{ sub, namespace }`).

```bash
npm install @fastify/secure-session
```

```ts
import fastifySecureSession from '@fastify/secure-session';

await app.register(fastifySecureSession, {
    secret: process.env.SESSION_SECRET, // at least 32 characters
    salt: process.env.SESSION_SALT, // 16 characters
    cookie: { path: '/', httpOnly: true, secure: true, sameSite: 'lax' },
});
```

A cookie session cannot be revoked on the server: a logout clears the cookie of the browser, but a copy of the old cookie stays valid until it expires. Use a store when you need to revoke sessions.

## Log in, recognize, log out

```ts
@Controller('auth')
export class AuthController {
    // checks the email and the password, and stores the user in the session
    @Post('login')
    @Auth({ strategies: { emailpassword: { session: true } }, required: true })
    login(@CurrentUser() user: User) {
        return { id: user.id };
    }

    // the user of the session
    @Get('me')
    @Auth({ strategies: {}, fromSession: true, required: true })
    me(@CurrentUser() user: User) {
        return user;
    }

    @Post('logout')
    @HttpCode(200)
    @Auth({ strategies: {}, fromSession: true, required: true })
    async logout(@Req() request: Request) {
        await sessionLogOut(request);
        return { success: true };
    }
}
```

- `session: true` on a strategy stores the user in the session when it authenticates the request. Any strategy works: `emailpassword`, `jwt`, a passport OAuth strategy...
- `fromSession: true` tries the user of the session first. Combine it with other strategies to accept a cookie or a token: `{ strategies: { jwt: {} }, fromSession: true }`.
- `sessionLogOut(request)` removes the user from the session. `request.logOut(callback)` (passport style) works too.

## What is stored

The session stores `{ sub, namespace }`, built by the [auth provider](Auth-Providers), under `session.passport.user` (the place passport uses, so sessions created with 0.4 keep working). On each request the user is loaded again with `findById()`: if it does not exist anymore, it is removed from the session and the request is not authenticated.

Change the session property with the `sessionKey` module option.

## Session fixation

A login regenerates the session (a new id), so an attacker cannot fix the session id before the login. The data stored in the session before the login is lost; keep it with `keepSessionInfo: true`:

```ts
@Auth({ strategies: { emailpassword: { session: true, keepSessionInfo: true } }, required: true })
```

## Log in from code

After a sign up, a magic link or an invitation, log the user in yourself:

```ts
await sessionLogIn(request, authService.serializeUser(user));
```

---

**Previous:** [Tokens (JWT)](JWT) · **Next:** [Scopes and roles](Scopes)
