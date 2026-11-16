# Sessions

A web application logs its users in once, and recognizes them with a cookie on the next requests. The library stores the user in the session of your HTTP adapter (no passport needed). These setups are tested: express with express-session, fastify with @fastify/session or @fastify/secure-session ([sessions.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/sessions.e2e.spec.ts)).

## Setup

### express

```bash
npm install express-session
```

```ts
// main.ts
import { NestFactory } from '@nestjs/core';
import session from 'express-session';

import { AppModule } from './app.module';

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
await app.listen(3000);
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
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';

import { AppModule } from './app.module';

const app = await NestFactory.create<NestFastifyApplication>(AppModule, new FastifyAdapter());
await app.register(fastifyCookie);
await app.register(fastifySession, {
    secret: process.env.SESSION_SECRET, // at least 32 characters
    cookie: { httpOnly: true, secure: true, sameSite: 'lax' },
    // store: a Redis or database store in production
});
await app.listen(3000);
```

### fastify, in an encrypted cookie

[@fastify/secure-session](https://github.com/fastify/fastify-secure-session) keeps the whole session in an encrypted cookie: no store to run. Keep the session small (the user is stored as `{ sub, namespace }`).

```bash
npm install @fastify/secure-session
```

```ts
// main.ts
import fastifySecureSession from '@fastify/secure-session';
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';

import { AppModule } from './app.module';

const app = await NestFactory.create<NestFastifyApplication>(AppModule, new FastifyAdapter());
await app.register(fastifySecureSession, {
    secret: process.env.SESSION_SECRET, // at least 32 characters
    salt: process.env.SESSION_SALT, // 16 characters
    cookie: { path: '/', httpOnly: true, secure: true, sameSite: 'lax' },
});
await app.listen(3000);
```

A cookie session cannot be revoked on the server: a logout clears the cookie of the browser, but a copy of the old cookie stays valid until it expires. Use a store when you need to revoke sessions.

## Log in, recognize, log out

```ts
// auth.controller.ts
import { Controller, Get, HttpCode, Post, Req } from '@nestjs/common';
import { Auth, CurrentUser, sessionLogOut } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('auth')
export class AuthController {
    // checks the email and the password, and stores the user in the session
    @Post('login')
    @HttpCode(200)
    @Auth({ strategies: { emailpassword: {} }, saveSession: true, required: true })
    login(@CurrentUser() user: User) {
        return { email: user.email };
    }

    // the user of the session cookie
    @Get('me')
    @Auth({ strategies: {}, fromSession: true, required: true })
    me(@CurrentUser() user: User) {
        return { email: user.email };
    }

    @Post('logout')
    @HttpCode(200)
    @Auth({ strategies: {}, fromSession: true, required: true })
    async logout(@Req() request: any) {
        await sessionLogOut(request);
        return { success: true };
    }
}
```

```bash
curl -c cookies.txt -X POST localhost:3000/auth/login -H 'content-type: application/json' \
     -d '{"email":"john@example.com","password":"s3cret!"}'
# 200 {"email":"john@example.com"}, and a session cookie

curl -b cookies.txt localhost:3000/auth/me
# 200 {"email":"john@example.com"}

curl -b cookies.txt -X POST localhost:3000/auth/logout
# 200 {"success":true}

curl -b cookies.txt localhost:3000/auth/me
# 403 (no user in the session anymore)
```

- `saveSession: true` **writes** the user into the session once a strategy authenticated the request: it makes a route a login route. It works with any strategy: `emailpassword`, `jwt`, a [passport](Passport-Strategies) OAuth strategy...
- `fromSession: true` **reads** the user of the session first, on the next requests. `strategies: {}` means: only the session. Combine them to accept a session cookie **or** a token: `@Auth({ strategies: { jwt: {} }, fromSession: true })`.
- `sessionLogOut(request)` removes the user from the session. `request.logOut(callback)`, the passport style, works too.

## What is stored

The session stores `{ sub, namespace }` (see [Concepts](Concepts)) under `session.passport.user`, the place passport uses: a session created by a passport application keeps working. Change the property with the `sessionKey` module option.

On each request, the user is loaded again with `findById()`. If it does not exist anymore, it is removed from the session, and the request is not authenticated.

## Session fixation

A login regenerates the session: it gets a new id, so an attacker cannot give a session id to a victim before the login and reuse it after. The data stored in the session before the login (a cart...) is lost, unless you keep it with `keepSessionInfo: true`:

```ts
@Auth({ strategies: { emailpassword: {} }, saveSession: true, keepSessionInfo: true, required: true })
```

## Log in from your code

After a sign up, a magic link or an invitation, log the user in yourself:

```ts
// auth.controller.ts
import { Body, Controller, Post, Req } from '@nestjs/common';
import { AuthService, sessionLogIn } from 'nestjs-authentication';

import { UsersService } from './users/users.service';

@Controller('auth')
export class SignUpController {
    constructor(
        private readonly users: UsersService,
        private readonly auth: AuthService,
    ) {}

    @Post('signup')
    async signUp(@Req() request: any, @Body() body: { email: string; password: string }) {
        const user = await this.users.register(body.email, body.password);
        await sessionLogIn(request, this.auth.serializeUser(user));
        return { id: user.id };
    }
}
```

## Common problems

| Symptom                                      | Cause                                                                         |
| -------------------------------------------- | ----------------------------------------------------------------------------- |
| 500 `Login sessions require session support` | no session middleware: see [Setup](#setup)                                    |
| logged out after each restart                | the default stores keep the sessions in memory: use a Redis or database store |
| the cookie is not sent back by the browser   | `cookie.secure: true` needs https; `sameSite` blocks cross-site requests      |

---

**Previous:** [Identity providers](Identity-Providers) · **Next:** [Custom strategies](Custom-Strategies)
