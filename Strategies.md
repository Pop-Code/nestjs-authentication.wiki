# Strategies

A strategy authenticates a request: it reads the credentials (a token, a session, an api key...) and returns the user. The guard tries the strategies in order; the first one that authenticates the request wins.

## Built-in strategies

| Name            | Class                   | Credentials                                                              | Provided                     |
| --------------- | ----------------------- | ------------------------------------------------------------------------ | ---------------------------- |
| `jwt`           | `JwtStrategy`           | a JSON web token (jsonwebtoken), see [JWT](JWT)                          | when the `jwt` option is set |
| `emailpassword` | `EmailPasswordStrategy` | `email` and `password` in the body (or the query)                        | always                       |
| `session`       | `SessionStrategy`       | the user stored in the session (`fromSession`), see [Sessions](Sessions) | always                       |

They load the users with the [auth providers](Auth-Providers) of their namespace. passport is not needed for them.

## Your own strategy

Implement `AuthStrategy`: `authenticate()` returns the result when the credentials are valid, `undefined` when there are none or they are not valid (the next strategy is tried), and throws for the other errors.

```ts
import { Injectable } from '@nestjs/common';
import { AuthStrategy, AuthStrategyContext, AuthStrategyResult } from 'nestjs-authentication';

@Injectable()
export class ApiKeyStrategy implements AuthStrategy<ApiClient> {
    readonly name = 'apikey';

    constructor(private readonly clients: ApiClientRepository) {}

    async authenticate({ request }: AuthStrategyContext): Promise<AuthStrategyResult<ApiClient> | undefined> {
        const key = request.headers['x-api-key'];
        const client = typeof key === 'string' ? await this.clients.findByKey(key) : undefined;
        return client ? { user: client, namespace: 'api', scopes: client.scopes } : undefined;
    }
}
```

```ts
AuthModule.registerStrategies([ApiKeyStrategy], [ApiClientModule]); // the modules that provide its dependencies
```

```ts
@Auth({ strategies: { apikey: {}, jwt: {} }, required: true })
```

The context has the `request` of the [transport](Transports) (`headers`, `query`, `body`, `session`), the `response`, the `transport` name, the NestJS `executionContext`, and the `options` of the strategy in the guard. A strategy works on every transport.

The result:

| Property    | Description                                                                      |
| ----------- | -------------------------------------------------------------------------------- |
| `user`      | the authenticated user                                                           |
| `namespace` | the namespace of the user (in the [auth context](Auth-Context))                  |
| `info`      | set in `request.authInfo[strategyName]` and the auth context                     |
| `scopes`    | the [scopes](Scopes) granted to the request                                      |
| `handled`   | `true` if the strategy sent the response (a redirect): the handler is not called |

A registered strategy with the name of a built-in one replaces it.

## passport strategies

passport is optional. Install it to use the strategies of its ecosystem (OAuth providers, SAML, LDAP...):

```bash
npm install passport passport-google-oauth20 @nestjs/passport
```

Register the strategy in passport as usual, e.g. with `@nestjs/passport`:

```ts
@Injectable()
export class GoogleStrategy extends PassportStrategy(Strategy, 'google') {
    constructor(private readonly users: UserService) {
        super({ clientID, clientSecret, callbackURL: '/auth/google/callback' });
    }

    async validate(accessToken: string, refreshToken: string, profile: Profile) {
        return await this.users.findOrCreateFromGoogle(profile);
    }
}
```

Then name it in the guard: a name that is not a registered strategy is looked up in passport (`PassportAuthStrategy`).

```ts
@Controller('auth/google')
export class GoogleController {
    // redirects to Google
    @Get()
    @Auth({ strategies: { google: { scope: ['email', 'profile'] } } })
    login() {}

    // Google redirects back here: logs the user in and stores it in the session
    @Get('callback')
    @Auth({ strategies: { google: { session: true } }, required: true })
    callback(@CurrentUser() user: User) {}
}
```

- The guard logs the user in (passport is called with `session: false`): no passport serializer is needed, `session: true` stores `user.authSerialize()` in the session.
- A strategy that redirects ends the request: the handler is not called.
- passport strategies work with the [transports](Transports) that have a request passport understands: http, and the requests built for GraphQL, websockets and microservices (headers, query, body).
