# Sessions

A web application logs its users in once, and recognizes them with a cookie on the next requests. The library stores the user in the session of [express-session](https://github.com/expressjs/session) (no passport needed).

## Setup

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
