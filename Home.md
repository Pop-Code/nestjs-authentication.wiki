# nestjs-authentication

nestjs-authentication adds authentication to a [NestJS](https://nestjs.com) application with [passport](https://www.passportjs.org), and loads the users from several sources.

- **`AuthGuard`**: one guard that tries one or more passport strategies in order, optionally from the session first, and rejects the request or lets it go through without a user
- **Strategies**: `emailpassword` (passport-local) and `jwt` (passport-jwt) are built in, and any passport strategy works with the guard
- **Auth providers** per **namespace**: the users of each namespace (`default`, `admin`, `api`...) are loaded by their own provider, from a database, an api or the memory
- **Sessions**: the user is stored in the session as a small payload, and loaded back on each request
- **Encryptor**: checks the passwords; the default one is aes-256-ctr, use your own for bcrypt, argon2...
- http and GraphQL (http and websocket) contexts

## Requirements

| nestjs-authentication | NestJS     | @nestjs/passport | passport | Node.js  |
| --------------------- | ---------- | ---------------- | -------- | -------- |
| 0.5.x                 | 10, 11, 12 | 10, 11, 12       | 0.6, 0.7 | >= 22.12 |
| 0.4.x                 | 8          | 8                | 0.5      | >= 14    |

## Guides

1. [Getting started](Getting-Started): install, configure, log in a user
2. [Auth providers](Auth-Providers): namespaces, user providers, your own provider
3. [Guard](Guard): `AuthGuard` options, several strategies, auth info, scopes, GraphQL
4. [Sessions](Sessions): express-session, the serializer, logout
5. [JWT](JWT): configure, sign and verify tokens
6. [Encryptor](Encryptor): the default encryptor, bcrypt / argon2
7. [Upgrading](Upgrading) from 0.4

The full API reference is generated with typedoc: <https://pop-code.github.io/nestjs-authentication>.
