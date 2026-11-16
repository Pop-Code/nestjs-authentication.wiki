# Users

This page shows how the library finds your users: with an **auth provider** that calls your code. Your users keep their own shape: no interface to implement, no base class.

The code runs in [users.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/users.e2e.spec.ts).

## The users of the app

The [Getting started](Getting-Started) app registers one auth provider:

```ts
// app.module.ts
import { AuthModule, EmailPasswordAuthProvider, ENCRYPTOR, IEncryptor } from 'nestjs-authentication';

import { User } from './users/user';
import { UsersModule } from './users/users.module';
import { UsersService } from './users/users.service';

AuthModule.registerAuthProviders(
    [
        {
            provide: 'USERS_AUTH_PROVIDER',
            inject: [ENCRYPTOR, UsersService],
            useFactory: (encryptor: IEncryptor, users: UsersService) =>
                new EmailPasswordAuthProvider<User>({
                    encryptor,
                    findById: (id) => users.findById(id),
                    findByEmail: (email) => users.findByEmail(email),
                    getId: (user) => user.id,
                    getPasswordHash: (user) => user.passwordHash,
                    updatePasswordHash: (user, hash) => users.updatePasswordHash(user, hash),
                }),
        },
    ],
    [UsersModule], // the modules that provide the injected services
);
```

`registerAuthProviders()` takes NestJS providers, so the auth provider can use your services. The second argument lists the modules of these services.

## What EmailPasswordAuthProvider calls

| When                                               | It calls               | Then                                                       |
| -------------------------------------------------- | ---------------------- | ---------------------------------------------------------- |
| a login (`POST /auth/login` with email + password) | `findByEmail(email)`   | checks the password against `getPasswordHash(user)`        |
| a request with a token, or a session               | `findById(id)`         | nothing else: the token or the session is already verified |
| a token or a session is created                    | `getId(user)`          | stores `{ sub: id, namespace: 'default' }`                 |
| a login with an outdated hash                      | `updatePasswordHash()` | see [Passwords](Encryptor#migrate-the-stored-passwords)    |

Your functions return the user, or `undefined` when there is none. They receive only an id or an email: never the password, never the whole token.

| Option               | Required | Default                                       |
| -------------------- | -------- | --------------------------------------------- |
| `encryptor`          | yes      |                                               |
| `findById`           | yes      |                                               |
| `findByEmail`        | yes      |                                               |
| `getId`              | no       | `user._id ?? user.id`                         |
| `getPasswordHash`    | no       | `user.passwordEncrypted ?? user.passwordHash` |
| `updatePasswordHash` | no       | none: the outdated hashes are kept            |
| `namespace`          | no       | `default`                                     |

The ids are stored in the tokens and the sessions as JSON: a Mongo `ObjectId` comes back as a string in `findById()`.

## Users and admins: namespaces

When two kinds of users live in different places (or have different rules), give each one its auth provider, with a **namespace**. Here, the admins have another shape and are kept in memory:

```ts
// admins/admins.module.ts
import { Module } from '@nestjs/common';
import { MemoryUserProvider } from 'nestjs-authentication';

export interface Admin {
    uuid: string;
    login: string;
    hash: string;
}

export const ADMINS = 'ADMINS';

@Module({
    providers: [
        {
            provide: ADMINS,
            useFactory: () => new MemoryUserProvider<Admin>({ getId: (a) => a.uuid, getEmail: (a) => a.login }),
        },
    ],
    exports: [ADMINS],
})
export class AdminsModule {}
```

```ts
// app.module.ts
import {
    AuthModule,
    EmailPasswordAuthProvider,
    ENCRYPTOR,
    IEncryptor,
    MemoryUserProvider,
} from 'nestjs-authentication';

import { Admin, ADMINS, AdminsModule } from './admins/admins.module';

AuthModule.registerAuthProviders(
    [
        {
            provide: 'ADMINS_AUTH_PROVIDER',
            inject: [ENCRYPTOR, ADMINS],
            useFactory: (encryptor: IEncryptor, admins: MemoryUserProvider<Admin>) =>
                new EmailPasswordAuthProvider<Admin>({
                    namespace: 'admin',
                    encryptor,
                    findById: (id) => admins.findById(id),
                    findByEmail: (email) => admins.findByEmail(email),
                    getId: (admin) => admin.uuid,
                    getPasswordHash: (admin) => admin.hash,
                }),
        },
    ],
    [AdminsModule],
);
```

The login route gives the namespace of the user to its token:

```ts
// auth.controller.ts
import { Controller, Get, Post } from '@nestjs/common';
import { Auth, AuthContext, CurrentAuth, CurrentUser, JwtStrategy } from 'nestjs-authentication';

@Controller('auth')
export class AuthController {
    constructor(private readonly jwt: JwtStrategy) {}

    // POST /auth/login for the users, POST /auth/login?namespace=admin for the admins
    @Post('login')
    @Auth({ strategies: { emailpassword: {} } })
    login(@CurrentUser() user: unknown, @CurrentAuth() auth: AuthContext) {
        return { token: this.jwt.signUser(user, { namespace: auth.namespace, expiresIn: '1h' }) };
    }

    @Get('me')
    @Auth()
    me(@CurrentAuth() auth: AuthContext) {
        return { namespace: auth.namespace };
    }
}
```

```bash
curl -X POST localhost:3000/auth/login -H 'content-type: application/json' \
     -d '{"email":"john@example.com","password":"user-secret"}'                         # a user
curl -X POST 'localhost:3000/auth/login?namespace=admin' -H 'content-type: application/json' \
     -d '{"email":"admin@example.com","password":"admin-secret"}'                       # an admin
```

- The namespace of a login is the `namespace` query parameter or body field; `default` when there is none.
- An admin cannot log in as a user, and a user not as an admin: each namespace only looks in its own place (401).
- An unknown namespace returns a 404.
- The token stores the namespace (`{ sub, namespace: 'admin' }`), so the next requests are loaded by the right auth provider.

## Users in memory

`MemoryUserProvider` keeps users in a `Map`: for tests, demos and a few fixed users. It has `findById()`, `findByEmail()` and `registerUser()`, and reads your users with `getId` / `getEmail` (default: `_id ?? id` and `email`).

## Users without a password

API clients, or the users of an [identity provider](Identity-Providers), have no password. Implement `IAuthProvider` yourself: see [Identity providers](Identity-Providers#3-load-your-users) for a complete example.

---

**Previous:** [Protect routes](Guard) · **Next:** [Passwords](Encryptor)
