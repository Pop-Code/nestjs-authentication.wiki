# Getting started

## Install

```bash
npm install nestjs-authentication
# for login sessions
npm install express-session
# optional: passport strategies (OAuth providers, SAML, LDAP...)
npm install passport
```

`@nestjs/common` and `@nestjs/core` are peer dependencies. passport is optional: the built-in strategies do not use it.

## Configure the module

Configure the module once, in the root module. It is global.

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AuthModule, ExtractJwt, ScryptEncryptor } from 'nestjs-authentication';

@Module({
    imports: [
        AuthModule.forRootAsync({
            imports: [ConfigModule],
            inject: [ConfigService],
            useFactory: (config: ConfigService) => ({
                // hashes and checks the passwords (see Encryptor)
                encryptor: new ScryptEncryptor(),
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
The built-in `AuthMemoryUserProvider` handles users with an `_id`, an `email` and a `passwordEncrypted` (`MemoryUser`). Despite its name, the users are stored wherever you want: it reads them with your repository.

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
`AuthMemoryUserProvider` finds the user with a **user provider**, anything with a `findOne(query)` method (your repository, or `MemoryUserProvider` for users in memory), and checks the password with the encryptor:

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

`users.findOne()` receives `{ email, password }` on login, and the session or token payload (`{ _id, namespace, ... }`) afterwards: read only `_id` or `email` from it, never query your database with the whole object (it holds the password in clear text on login). See [Auth providers](Auth-Providers#your-user-provider).

When you create a user, store `await encryptor.encrypt(password)` in `passwordEncrypted` (inject it with `@InjectEncryptor()`).

## Protect the routes

```ts
// auth.controller.ts
import { Controller, Get, Post } from '@nestjs/common';
import { Auth, CurrentUser } from 'nestjs-authentication';

@Controller('auth')
export class AuthController {
    // email and password in the body: logs the user in and stores it in the session
    @Post('login')
    @Auth({ strategies: { emailpassword: { session: true } }, required: true })
    login(@CurrentUser() user: User) {
        return user;
    }

    // the user of the session, 403 if there is none
    @Get('me')
    @Auth({ strategies: {}, fromSession: true, required: true })
    me(@CurrentUser() user: User) {
        return user;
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
