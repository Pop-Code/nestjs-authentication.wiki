# Getting started

## Install

```bash
npm install nestjs-authentication @nestjs/passport passport
# for login sessions
npm install express-session
```

`@nestjs/common`, `@nestjs/core`, `@nestjs/passport` and `passport` are peer dependencies: your application provides them, so there is only one passport instance.

## Configure the module

Configure the module once, in the root module. It is global.

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { ExtractJwt } from 'passport-jwt';
import { AuthModule } from 'nestjs-authentication';

@Module({
    imports: [
        AuthModule.forRootAsync({
            imports: [ConfigModule],
            inject: [ConfigService],
            useFactory: (config: ConfigService) => ({
                // the default encryptor (aes-256-ctr): a 32 bytes key and a 16 bytes iv, as hex strings
                encrypt: { key: config.getOrThrow('AUTH_KEY'), iv: config.getOrThrow('AUTH_IV') },
                // optional: enables the jwt strategy
                jwt: {
                    secretOrKey: config.getOrThrow('JWT_SECRET'),
                    jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
                },
            }),
        }),
    ],
})
export class AppModule {}
```

Generate a key and an iv with `node -e "const c=require('crypto');console.log(c.randomBytes(32).toString('hex'),c.randomBytes(16).toString('hex'))"`.
`AuthModule.forRoot({ ... })` takes the same options without a factory.

The module provides:

| Provider                | Description                                                            |
| ----------------------- | ---------------------------------------------------------------------- |
| `AuthService`           | holds the auth providers and loads the users                           |
| `ENCRYPTOR`             | the encryptor used to check the passwords (see [Encryptor](Encryptor)) |
| `Encryptor`             | the default encryptor, when `encrypt` is set                           |
| `EmailPasswordStrategy` | the `emailpassword` passport strategy                                  |
| `JwtStrategy`           | the `jwt` passport strategy, when `jwt` is set (`undefined` otherwise) |
| `UserSerializer`        | stores the users in the session and loads them back                    |

It also applies `passport.initialize()` to all the routes.

## Define the users

A user implements `IAuthUser`: `authSerialize()` returns what is stored in the session (and what you put in a token) to load it back.
The built-in `AuthMemoryUserProvider` handles users with an `_id`, an `email` and a `passwordEncrypted` (`MemoryUser`):

```ts
// user.ts
import { MemoryUser } from 'nestjs-authentication';

export class User implements MemoryUser {
    _id: string;
    email: string;
    passwordEncrypted: string;

    authSerialize() {
        return { _id: this._id, namespace: 'default' };
    }
}
```

## Register an auth provider

An auth provider loads the users of a namespace. The `default` namespace is used when the request has none.
`AuthMemoryUserProvider` finds the user with a user provider (anything with a `findOne(query)` method: your repository, or the `MemoryUserProvider`) and checks the password with the encryptor:

```ts
// app.module.ts
import { AuthMemoryUserProvider, AuthModule, ENCRYPTOR, IEncryptor } from 'nestjs-authentication';

@Module({
    imports: [
        AuthModule.forRootAsync({ ... }),
        AuthModule.registerAuthProviders([
            {
                provide: 'USER_AUTH_PROVIDER',
                inject: [ENCRYPTOR, UserRepository],
                useFactory: (encryptor: IEncryptor, users: UserRepository) =>
                    new AuthMemoryUserProvider<User>('default', users, encryptor)
            }
        ])
    ]
})
export class AppModule {}
```

`users.findOne()` receives `{ email, password }` on login, and the session or token payload (`{ _id, namespace }`) afterwards. See [Auth providers](Auth-Providers).

When you create a user, store `await encryptor.encrypt(password)` in `passwordEncrypted`.

## Protect the routes

```ts
// auth.controller.ts
import { Controller, Get, Post, Req, UseGuards } from '@nestjs/common';
import { Request } from 'express';
import { AuthGuard } from 'nestjs-authentication';

@Controller('auth')
export class AuthController {
    // email and password in the body: logs the user in and stores it in the session
    @Post('login')
    @UseGuards(new AuthGuard({ strategies: { emailpassword: { session: true } }, required: true }))
    login(@Req() req: Request) {
        return req.user;
    }

    // the user of the session, 403 if there is none
    @Get('me')
    @UseGuards(new AuthGuard({ strategies: {}, fromSession: true, required: true }))
    me(@Req() req: Request) {
        return req.user;
    }
}
```

Sessions need a session middleware:

```ts
// main.ts
import session from 'express-session';

const app = await NestFactory.create(AppModule);
app.use(session({ secret: process.env.SESSION_SECRET, resave: false, saveUninitialized: false }));
await app.listen(3000);
```

A failed login returns `403 Forbidden`. Next: [Auth providers](Auth-Providers).
