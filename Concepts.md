# Concepts

This page explains the words used everywhere in this documentation. Read it once: the guides are easier after.

## The path of a request

```
         ┌────────────┐   tries in order   ┌───────────────────────────────┐
request ─►  AuthGuard ├───────────────────►│ strategies                    │
         └─────┬──────┘                    │ jwt, emailpassword, session,  │
               │                           │ your own, passport...         │
               │                           └──────────────┬────────────────┘
               │                                          │ credentials
               │                                          ▼
               │                           ┌───────────────────────────────┐
               │                           │ auth provider of the namespace│
               │                           │ finds the user (your code),   │
               │                           │ checks the password           │
               │                           └──────────────┬────────────────┘
               │                                          │ the user
               ▼                                          ▼
         scopes checked ◄──────────────── auth context: user, strategy, namespace, scopes
               │
               ▼
         your handler: @CurrentUser(), AuthContextService
```

## The words

**Guard.** The `AuthGuard` runs before your route handlers. The `AuthModule` registers it for the whole application; it acts on the routes marked with `@Auth()`, `@Public()` or `@RequireScopes()`. See [Protect routes](Guard).

**Strategy.** A way to authenticate a request: read some credentials, and return the user. Built in:

| Strategy        | Reads                                 |
| --------------- | ------------------------------------- |
| `jwt`           | a token in the `Authorization` header |
| `emailpassword` | `email` and `password` in the body    |
| `session`       | the user stored in the session cookie |

You choose the strategies of each route: `@Auth({ strategies: { jwt: {} } })`. The guard tries them in order until one succeeds. You can write your own ([Custom strategies](Custom-Strategies)) or use a passport one ([Passport strategies](Passport-Strategies)).

**Auth provider.** It turns credentials into a user. The strategies do not know your database: they give the email and the password, or the id stored in a token, to an auth provider, which calls your code (`findById`, `findByEmail`) and checks the password. See [Users](Auth-Providers).

**Namespace.** The name of an auth provider. An application with one kind of user has one auth provider, named `default`. An application with users and admins in different tables has two: `default` and `admin`. The namespace of a user is stored in its token and its session, so the right auth provider loads it again.

**Encryptor.** It hashes the passwords when you create a user, and checks them on login. See [Passwords](Encryptor).

**Payload.** What a token or a session stores to find the user again: `{ sub: <the id of the user>, namespace: 'default' }`. Never the password, never the whole user.

**Auth context.** What the guard knows about the request once it is authenticated: the user, the strategy, the namespace, the scopes. You read it with `@CurrentUser()`, `@CurrentAuth()`, or the `AuthContextService`. See [The current user](Auth-Context).

**Scope.** A permission, like `orders:read`. A request gets its scopes from its token or from the roles of its user, and a route requires them with `@RequireScopes()`. See [Scopes and roles](Scopes).

**Transport.** The kind of request: http, GraphQL, WebSocket or microservice message. The guard and the decorators work the same on all of them. See [GraphQL](GraphQL), [WebSockets](WebSockets), [Microservices](Microservices).

---

**Previous:** [Getting started](Getting-Started) · **Next:** [Protect routes](Guard)
