# Getting started

You will build a small API where users **register**, **log in** to get a token, and call a **protected route**. The users are kept in memory, so you can run it without a database; the last step shows where your database goes.

The complete code of this page runs in the test suite of the library ([getting-started.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/getting-started.e2e.spec.ts)), so it stays correct. The other guides build on this app.

## 1. Install

In a NestJS 12 application:

```bash
npm install nestjs-authentication
```

That's all: the built-in strategies do not need passport.

## 2. Your user

Your user can have any shape. Here, an id, an email and a password hash:

```ts
// users/user.ts
export class User {
    constructor(
        public id: string,
        public email: string,
        public passwordHash: string,
    ) {}
}
```

## 3. A users service

It creates and finds the users. The passwords are hashed with the **encryptor** of the module (configured in step 4), injected with `@InjectEncryptor()`:

```ts
// users/users.service.ts
import { Injectable } from '@nestjs/common';
import { randomUUID } from 'crypto';
import { IEncryptor, InjectEncryptor } from 'nestjs-authentication';

import { User } from './user';

@Injectable()
export class UsersService {
    private readonly users = new Map<string, User>();

    constructor(@InjectEncryptor() private readonly encryptor: IEncryptor) {}

    async register(email: string, password: string): Promise<User> {
        const user = new User(randomUUID(), email, await this.encryptor.encrypt(password));
        this.users.set(user.id, user);
        return user;
    }

    async findById(id: string): Promise<User | undefined> {
        return this.users.get(id);
    }

    async findByEmail(email: string): Promise<User | undefined> {
        return [...this.users.values()].find((user) => user.email === email);
    }
}
```

```ts
// users/users.module.ts
import { Module } from '@nestjs/common';

import { UsersService } from './users.service';

@Module({
    providers: [UsersService],
    exports: [UsersService],
})
export class UsersModule {}
```

## 4. Configure the module

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import {
    AuthModule,
    EmailPasswordAuthProvider,
    ENCRYPTOR,
    IEncryptor,
    ScryptEncryptor,
    unauthorized,
} from 'nestjs-authentication';

import { AuthController } from './auth.controller';
import { User } from './users/user';
import { UsersModule } from './users/users.module';
import { UsersService } from './users/users.service';

@Module({
    imports: [
        AuthModule.forRoot({
            // hashes and checks the passwords
            encryptor: new ScryptEncryptor(),
            // signs and verifies the tokens
            jwt: { secretOrKey: process.env.JWT_SECRET ?? 'change-me', algorithms: ['HS256'] },
            // what @Auth() does: a valid token is required, else 401
            defaults: {
                strategies: { jwt: {} },
                required: true,
                exceptionFactory: unauthorized({ challenge: 'Bearer' }),
            },
        }),
        // how to find and read your users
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
                        }),
                },
            ],
            [UsersModule], // the module of UsersService
        ),
        UsersModule,
    ],
    controllers: [AuthController],
})
export class AppModule {}
```

- `AuthModule.forRoot()` configures the module once. It is global: `ENCRYPTOR`, `JwtStrategy`... can be injected anywhere.
- `EmailPasswordAuthProvider` checks an email and a password with your functions, and loads the user of a token by its id. See [Users](Auth-Providers).
- Use a strong `JWT_SECRET` in production (`openssl rand -base64 48`).

## 5. The routes

```ts
// auth.controller.ts
import { Body, Controller, Get, Post } from '@nestjs/common';
import { Auth, CurrentUser, JwtStrategy } from 'nestjs-authentication';

import { User } from './users/user';
import { UsersService } from './users/users.service';

@Controller('auth')
export class AuthController {
    constructor(
        private readonly users: UsersService,
        private readonly jwt: JwtStrategy<User>,
    ) {}

    @Post('register')
    async register(@Body() body: { email: string; password: string }) {
        const user = await this.users.register(body.email, body.password);
        return { id: user.id };
    }

    // checks the email and the password of the body, returns a token
    @Post('login')
    @Auth({ strategies: { emailpassword: {} } })
    login(@CurrentUser() user: User) {
        return { token: this.jwt.signUser(user, { expiresIn: '1h' }) };
    }

    // requires a valid token (the defaults)
    @Get('me')
    @Auth()
    me(@CurrentUser() user: User) {
        return { id: user.id, email: user.email };
    }
}
```

- `@Auth()` authenticates the route with the `defaults` of the module. `@Auth({ strategies: { emailpassword: {} } })` uses another strategy, and keeps the other defaults (`required`, the 401).
- `@CurrentUser()` injects the authenticated user.
- `signUser()` signs a token with the id of the user: `{ sub: user.id, namespace: 'default' }`.

## 6. Try it

```bash
npm run start

curl -X POST localhost:3000/auth/register -H 'content-type: application/json' \
     -d '{"email":"john@example.com","password":"s3cret!"}'
# {"id":"0b6c..."}

curl -X POST localhost:3000/auth/login -H 'content-type: application/json' \
     -d '{"email":"john@example.com","password":"s3cret!"}'
# {"token":"eyJhbGciOi..."}

curl localhost:3000/auth/me -H 'authorization: Bearer eyJhbGciOi...'
# {"id":"0b6c...","email":"john@example.com"}

curl -i localhost:3000/auth/me
# HTTP/1.1 401 Unauthorized
# WWW-Authenticate: Bearer
```

A wrong password also returns 401.

## 7. Use your database

Replace the `Map` of `UsersService` with your repository (TypeORM, Prisma, Mongo...): only `findById()`, `findByEmail()` and `register()` change, the auth configuration stays the same.

## What's next

| To...                                            | Read                                         |
| ------------------------------------------------ | -------------------------------------------- |
| understand the words used in these pages         | [Concepts](Concepts)                         |
| protect a whole controller, make routes public   | [Protect routes](Guard)                      |
| log users in with a cookie instead of a token    | [Sessions](Sessions)                         |
| add permissions to the tokens, or use roles      | [Scopes and roles](Scopes)                   |
| accept the tokens of Auth0, Cognito, Keycloak... | [Identity providers](Identity-Providers)     |
| use the same decorators on GraphQL or WebSockets | [GraphQL](GraphQL), [WebSockets](WebSockets) |

------------------------------------------------ | ------------------------------------------------ |
| protect a whole controller, make routes public | [Protect routes](Guard) |
| log users in with a cookie instead of a token | [Sessions](Sessions) |
| add permissions to the tokens | [Scopes and roles](Scopes) |
| accept the tokens of Auth0, Cognito, Keycloak... | [Tokens (JWT)](Identity-Providers) |
| use the same guard on GraphQL or websockets | [GraphQL, websockets, microservices](Transports) |

---

**Previous:** [Home](Home) · **Next:** [Concepts](Concepts)
