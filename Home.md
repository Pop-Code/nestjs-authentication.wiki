# nestjs-authentication

nestjs-authentication adds authentication to a [NestJS](https://nestjs.com) application, loads the users from several sources, and works on every transport. The [passport](https://www.passportjs.org) strategies work too, but passport is optional.

- **`AuthGuard`**: global with `@Auth()` / `@Public()`, or per route; tries one or more strategies in order, optionally from the session first
- **Strategies**: native `jwt` (jsonwebtoken, JWKS with jwks-rsa), `emailpassword` and `session`, your own (`AuthStrategy`), and any passport strategy by name
- **Scopes**: `@RequireScopes()` from the token claims or your roles, and the list of the scopes of the application
- **Auth providers** per **namespace**: the users of each namespace (`default`, `admin`, `api`...) are loaded by their own provider, from a database, an api or the memory
- **Sessions**: the user is stored in the session as a small payload, and loaded back on each request
- **Encryptor**: checks the passwords: scrypt built in, migration of legacy values on login, or your own (bcrypt, argon2...)
- **Every transport**: http (express, fastify), GraphQL (queries, mutations, subscriptions), websockets (socket.io, ws) and microservices
- **Auth context**: `@CurrentUser()`, `@CurrentAuth()`, and the `AuthContextService` in any service

## Requirements

| nestjs-authentication | NestJS     | passport                    | Node.js  |
| --------------------- | ---------- | --------------------------- | -------- |
| next                  | 10, 11, 12 | optional (0.6, 0.7)         | >= 22.12 |
| 0.5.x                 | 10, 11, 12 | 0.6, 0.7 + @nestjs/passport | >= 22.12 |
| 0.4.x                 | 8          | 0.5 + @nestjs/passport 8    | >= 14    |

## Guides

1. [Getting started](Getting-Started): install, configure, log in a user
2. [Auth providers](Auth-Providers): namespaces, user providers, your own provider
3. [Guard](Guard): the global guard and the decorators, options, errors, defaults
4. [Strategies](Strategies): the built-in ones, your own, passport strategies
5. [Scopes](Scopes): require scopes, granted scopes, list the scopes
6. [Transports](Transports): GraphQL (subscriptions), websockets, microservices, fastify, your own
7. [Auth context](Auth-Context): `@CurrentUser()`, `AuthContextService`, jobs and tests
8. [Sessions](Sessions): express-session, the serializer, logout
9. [JWT](JWT): configure, sign and verify tokens
10. [Encryptor](Encryptor): scrypt, migrating legacy passwords, bcrypt / argon2
11. [Upgrading](Upgrading) from 0.4 and 0.5

The full API reference is generated with typedoc: <https://pop-code.github.io/nestjs-authentication>.
