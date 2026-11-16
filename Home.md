# nestjs-authentication

nestjs-authentication adds authentication to a [NestJS](https://nestjs.com) application with [passport](https://www.passportjs.org), and loads the users from several sources.

- **`AuthGuard`**: one guard that tries one or more passport strategies in order, optionally from the session first, and rejects the request or lets it go through without a user
- **Strategies**: `emailpassword` (passport-local) and `jwt` (passport-jwt) are built in, and any passport strategy works with the guard
- **Auth providers** per **namespace**: the users of each namespace (`default`, `admin`, `api`...) are loaded by their own provider, from a database, an api or the memory
- **Sessions**: the user is stored in the session as a small payload, and loaded back on each request
- **Encryptor**: checks the passwords: scrypt built in, migration of legacy values on login, or your own (bcrypt, argon2...)
- **Every transport**: http (express, fastify), GraphQL (queries, mutations, subscriptions), websockets (socket.io, ws) and microservices
- **Auth context**: `@CurrentUser()`, `@CurrentAuth()`, and the `AuthContextService` in any service

## Requirements

| nestjs-authentication | NestJS     | @nestjs/passport | passport | Node.js  |
| --------------------- | ---------- | ---------------- | -------- | -------- |
| 0.5.x                 | 10, 11, 12 | 10, 11, 12       | 0.6, 0.7 | >= 22.12 |
| 0.4.x                 | 8          | 8                | 0.5      | >= 14    |

## Guides

1. [Getting started](Getting-Started): install, configure, log in a user
2. [Auth providers](Auth-Providers): namespaces, user providers, your own provider
3. [Guard](Guard): `AuthGuard` options, several strategies, errors, defaults, scopes
4. [Transports](Transports): GraphQL (subscriptions), websockets, microservices, fastify, your own
5. [Auth context](Auth-Context): `@CurrentUser()`, `AuthContextService`, jobs and tests
6. [Sessions](Sessions): express-session, the serializer, logout
7. [JWT](JWT): configure, sign and verify tokens
8. [Encryptor](Encryptor): scrypt, migrating legacy passwords, bcrypt / argon2
9. [Upgrading](Upgrading) from 0.4

The full API reference is generated with typedoc: <https://pop-code.github.io/nestjs-authentication>.
