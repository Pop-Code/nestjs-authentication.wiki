# nestjs-authentication

Authentication for [NestJS](https://nestjs.com) 12. Log users in with an email and a password, a token or a session, protect routes with a decorator, and read the current user anywhere. Your users keep their own shape, and it works the same on http (express, fastify), GraphQL, websockets and microservices. [passport](https://www.passportjs.org) strategies (Google, GitHub, SAML...) work too, but passport is optional.

```ts
@Controller('orders')
export class OrderController {
    @Get()
    @Auth() // a valid token, or 401
    @RequireScopes('orders:read')
    list(@CurrentUser() user: User) {}
}
```

## Where to start

**New here?** Follow [Getting started](Getting-Started): in a few minutes you have register, login and a protected route.

**Looking for something specific?**

| I want to...                                                      | Read                                             |
| ----------------------------------------------------------------- | ------------------------------------------------ |
| protect routes, make some public, return 401 instead of 403       | [Protect routes](Guard)                          |
| load my users from my database, have users and admins             | [Users](Auth-Providers)                          |
| hash passwords, migrate old hashes, use bcrypt or argon2          | [Passwords](Encryptor)                           |
| issue tokens, or accept the tokens of Auth0, Cognito, Keycloak... | [Tokens (JWT)](JWT)                              |
| log users in with a cookie (a web app)                            | [Sessions](Sessions)                             |
| check permissions or roles                                        | [Scopes and roles](Scopes)                       |
| add API keys, "Sign in with Google", or any passport strategy     | [Strategies](Strategies)                         |
| protect GraphQL resolvers, websocket gateways, microservices      | [GraphQL, websockets, microservices](Transports) |
| get the current user in a service or a job                        | [The current user](Auth-Context)                 |
| test my routes and services                                       | [Testing](Testing)                               |
| see every option                                                  | [Configuration](Configuration)                   |
| upgrade from 0.4                                                  | [Upgrading](Upgrading)                           |

## How it works

```
request ─► AuthGuard ─► strategies, in order: jwt, emailpassword, session, yours, passport...
                            │ credentials (token, password, session, API key...)
                            ▼
                        auth provider of the namespace ─► your functions: findById, findByEmail...
                            │ the user                    the encryptor checks the password
                            ▼
                        @CurrentUser(), AuthContextService, scopes
```

1. The **guard** runs on the routes with `@Auth()`. It tries the **strategies** until one authenticates the request.
2. A **strategy** reads the credentials: a token, a session, an email and a password, an API key...
3. The **auth provider** of the user's **namespace** (`default`, `admin`...) loads the user with your functions, and checks the password with the **encryptor**.
4. The user is available with `@CurrentUser()` and the `AuthContextService`, with its **scopes**.

## Requirements

| nestjs-authentication | NestJS | passport                 | Node.js  |
| --------------------- | ------ | ------------------------ | -------- |
| 0.5.x                 | 12     | optional (0.6, 0.7)      | >= 22.12 |
| 0.4.x                 | 8      | 0.5 + @nestjs/passport 8 | >= 14    |

## Links

- [API reference](https://pop-code.github.io/nestjs-authentication)
- [Changelog](https://github.com/Pop-Code/nestjs-authentication/blob/master/CHANGELOG.md)
- [Issues](https://github.com/Pop-Code/nestjs-authentication/issues)

---

**Next:** [Getting started](Getting-Started)
