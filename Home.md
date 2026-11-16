# nestjs-authentication

Authentication for [NestJS](https://nestjs.com) 12.

- Log users in with an **email and a password**, a **token** (JWT), a **session** cookie, an **API key**, or an **identity provider** (Auth0, Cognito, Keycloak, Entra ID, Google...)
- Protect routes with a decorator, `@Auth()`, and check permissions with `@RequireScopes()`
- Get the current user with `@CurrentUser()`, or in any service with the `AuthContextService`
- The same decorators on **http** (express, fastify), **GraphQL**, **WebSockets** and **microservices**
- Your users keep their own shape: you say how to find them
- [passport](https://www.passportjs.org) strategies work too, but passport is optional

```ts
import { Controller, Get } from '@nestjs/common';
import { Auth, CurrentUser, RequireScopes } from 'nestjs-authentication';

import { User } from './users/user';

@Controller('orders')
export class OrdersController {
    @Get()
    @Auth() // a valid token, else 401
    @RequireScopes('orders:read') // and the orders:read permission, else 403
    list(@CurrentUser() user: User) {
        return { owner: user.email, orders: [] };
    }
}
```

## Where to start

1. [Getting started](Getting-Started): a working API with register, login and a protected route, in a few minutes.
2. [Concepts](Concepts): the few words used in this documentation (strategy, auth provider, namespace...).
3. Then the guide of what you need:

| I want to...                                                    | Read                                       |
| --------------------------------------------------------------- | ------------------------------------------ |
| protect routes, make some public, choose 401 or 403             | [Protect routes](Guard)                    |
| load my users from my database, have users and admins           | [Users](Auth-Providers)                    |
| hash the passwords, use bcrypt or argon2, migrate old hashes    | [Passwords](Encryptor)                     |
| issue and verify tokens                                         | [Tokens (JWT)](JWT)                        |
| accept the tokens of Auth0, Cognito, Keycloak, Entra ID, Google | [Identity providers](Identity-Providers)   |
| log users in with a cookie, with express or fastify             | [Sessions](Sessions)                       |
| accept API keys, or any other credentials                       | [Custom strategies](Custom-Strategies)     |
| use a passport strategy (HTTP Basic, OAuth, SAML...)            | [Passport strategies](Passport-Strategies) |
| check permissions or roles                                      | [Scopes and roles](Scopes)                 |
| protect GraphQL queries and subscriptions                       | [GraphQL](GraphQL)                         |
| protect socket.io or ws gateways                                | [WebSockets](WebSockets)                   |
| protect microservice message handlers                           | [Microservices](Microservices)             |
| read the credentials of another kind of request                 | [Custom transports](Custom-Transports)     |
| get the current user in a service or a job                      | [The current user](Auth-Context)           |
| test my routes and services                                     | [Testing](Testing)                         |
| see every option                                                | [Configuration](Configuration)             |

Every code example of this documentation runs in the test suite of the library ([test/docs](https://github.com/Pop-Code/nestjs-authentication/tree/master/test/docs)).

## Requirements

- NestJS 12, Node.js 22.12 or later
- passport 0.6 or 0.7, only for the [passport strategies](Passport-Strategies)

## Links

- [API reference](https://pop-code.github.io/nestjs-authentication)
- [Changelog](https://github.com/Pop-Code/nestjs-authentication/blob/master/CHANGELOG.md)
- [Issues](https://github.com/Pop-Code/nestjs-authentication/issues)

---

**Next:** [Getting started](Getting-Started)
