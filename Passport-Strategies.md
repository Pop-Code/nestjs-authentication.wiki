# Passport strategies

[passport](https://www.passportjs.org) has more than 500 strategies: HTTP Basic, OAuth providers (Google, GitHub, Facebook...), SAML, LDAP... They all work with the guard. passport is optional: install it only for them.

The code of the first example runs in [passport-strategies.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/passport-strategies.e2e.spec.ts).

## How it works

1. You register a strategy in passport, usually with `@nestjs/passport`, under a name.
2. You use this name in `@Auth()`, like a built-in strategy.
3. When the guard does not know a name, it asks passport. The user returned by passport is logged in by the guard: no passport serializer, no `passport.initialize()`.

## Example: HTTP Basic auth

```bash
npm install passport @nestjs/passport passport-http
npm install -D @types/passport-http
```

```ts
// basic.strategy.ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { IEncryptor, InjectEncryptor } from 'nestjs-authentication';
import { BasicStrategy } from 'passport-http';

import { User } from './users/user';
import { UsersService } from './users/users.service';

@Injectable()
export class HttpBasicStrategy extends PassportStrategy(BasicStrategy, 'basic') {
    constructor(
        private readonly users: UsersService,
        @InjectEncryptor() private readonly encryptor: IEncryptor,
    ) {
        super();
    }

    // passport calls it with the credentials of the "Authorization: Basic" header
    async validate(email: string, password: string): Promise<User | false> {
        const user = await this.users.findByEmail(email);
        if (user === undefined || !(await this.encryptor.compare?.(password, user.passwordHash))) {
            return false;
        }
        return user;
    }
}
```

```ts
// status.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Auth, CurrentUser } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('status')
export class StatusController {
    @Get()
    @Auth({ strategies: { basic: {} } }) // the name given to PassportStrategy()
    status(@CurrentUser() user: User) {
        return { email: user.email };
    }
}
```

```ts
// app.module.ts
@Module({
    imports: [/* AuthModule.forRoot(...), UsersModule, as in Getting started */],
    controllers: [StatusController],
    providers: [HttpBasicStrategy], // creating the provider registers the strategy in passport
})
export class AppModule {}
```

```bash
curl -u john@example.com:s3cret! localhost:3000/status
# 200 {"email":"john@example.com"}
curl -u john@example.com:wrong localhost:3000/status
# 401
```

## Example: Sign in with Google

OAuth strategies work the same way, with two routes: one redirects the user to the provider, the other receives the user back.

```bash
npm install passport @nestjs/passport passport-google-oauth20
npm install -D @types/passport-google-oauth20
```

```ts
// google.strategy.ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Profile, Strategy } from 'passport-google-oauth20';

import { User } from './users/user';
import { UsersService } from './users/users.service';

@Injectable()
export class GoogleStrategy extends PassportStrategy(Strategy, 'google') {
    constructor(private readonly users: UsersService) {
        super({
            clientID: process.env.GOOGLE_CLIENT_ID,
            clientSecret: process.env.GOOGLE_CLIENT_SECRET,
            callbackURL: 'http://localhost:3000/auth/google/callback',
        });
    }

    // called after the user accepted on Google: return your user
    async validate(_accessToken: string, _refreshToken: string, profile: Profile): Promise<User> {
        return await this.users.findOrCreateByExternalId(`google|${profile.id}`, profile.emails?.[0]?.value);
    }
}
```

```ts
// google.controller.ts
import { Controller, Get } from '@nestjs/common';
import { Auth, CurrentUser, JwtStrategy } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('auth/google')
export class GoogleController {
    constructor(private readonly jwt: JwtStrategy<User>) {}

    // 1. redirects the browser to Google
    @Get()
    @Auth({ strategies: { google: { scope: ['email', 'profile'] } } })
    login() {
        // not called: the strategy sends the redirect
    }

    // 2. Google redirects back here: the user is authenticated
    @Get('callback')
    @Auth({ strategies: { google: {} }, required: true })
    callback(@CurrentUser() user: User) {
        return { token: this.jwt.signUser(user, { expiresIn: '1h' }) };
    }
}
```

- Add `saveSession: true` on the callback (`@Auth({ strategies: { google: {} }, saveSession: true, required: true })`) to log the user in with a [session](Sessions) instead of returning a token.
- The user is stored in tokens and sessions by the auth provider of the `default` namespace: `findById()` must find it by the id `getId()` returns.
- The library tests the redirect with a fake strategy that redirects like OAuth does; this Google example needs real Google credentials, so it is not run in the tests.

## Strategy options

The options of a strategy in `@Auth()` are given to passport (`scope`, `state`, `prompt`...). The session is handled by the guard (`saveSession`), never by passport.

---

**Previous:** [Custom strategies](Custom-Strategies) · **Next:** [Scopes and roles](Scopes)
