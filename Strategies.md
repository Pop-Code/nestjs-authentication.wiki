# Strategies

A strategy reads the credentials of a request and returns the user. The guard tries the strategies of a route in order; the first one that authenticates the request wins.

## Built-in strategies

| Name            | Credentials                                                             | Enabled                      |
| --------------- | ----------------------------------------------------------------------- | ---------------------------- |
| `jwt`           | a JSON web token, see [Tokens (JWT)](JWT)                               | with the `jwt` module option |
| `emailpassword` | `email` and `password` in the body (or the query)                       | always                       |
| `session`       | the user of the session (`fromSession: true`), see [Sessions](Sessions) | always                       |

## API keys: your own strategy

Implement `AuthStrategy`. `authenticate()` returns the user when the credentials are valid, `undefined` when there are none or they are wrong (the next strategy is tried), and throws for the other errors:

```ts
import { Injectable } from '@nestjs/common';
import { AuthStrategy, AuthStrategyContext } from 'nestjs-authentication';

@Injectable()
export class ApiKeyStrategy implements AuthStrategy<ApiClient> {
    readonly name = 'apikey';

    constructor(private readonly clients: ApiClientsService) {}

    async authenticate({ request }: AuthStrategyContext) {
        const key = request.headers['x-api-key'];
        const client = typeof key === 'string' ? await this.clients.findByKey(key) : undefined;
        return client ? { user: client, namespace: 'api', scopes: client.scopes } : undefined;
    }
}
```

```ts
AuthModule.registerStrategies([ApiKeyStrategy], [ApiClientsModule]); // the modules of its dependencies
```

```ts
@Auth({ strategies: { apikey: {}, jwt: {} }, required: true }) // an API key or a token
```

The context of `authenticate()`:

| Property           | Description                                                             |
| ------------------ | ----------------------------------------------------------------------- |
| `request`          | `headers`, `query`, `body`, `session`, on every [transport](Transports) |
| `response`         | the response, when the transport has one                                |
| `transport`        | `http`, `graphql`, `ws`, `rpc`...                                       |
| `options`          | the options of the strategy in `@Auth()`                                |
| `executionContext` | the NestJS execution context                                            |

Its result:

| Property    | Description                                                                      |
| ----------- | -------------------------------------------------------------------------------- |
| `user`      | the authenticated user (required)                                                |
| `namespace` | the namespace of the user, in the [auth context](Auth-Context)                   |
| `scopes`    | the [scopes](Scopes) of the request                                              |
| `info`      | anything else, in `@CurrentAuth()` and `request.authInfo[name]`                  |
| `handled`   | `true` if the strategy sent the response (a redirect): the handler is not called |

A strategy registered with the name of a built-in one replaces it (useful in [tests](Testing)).

## Sign in with Google, GitHub...: passport strategies

The passport ecosystem has strategies for most identity providers (OAuth, SAML, LDAP...). Install passport and the strategy:

```bash
npm install passport @nestjs/passport passport-google-oauth20
```

Register the strategy in passport, e.g. with `@nestjs/passport`:

```ts
@Injectable()
export class GoogleStrategy extends PassportStrategy(Strategy, 'google') {
    constructor(private readonly users: UsersService) {
        super({
            clientID: process.env.GOOGLE_ID,
            clientSecret: process.env.GOOGLE_SECRET,
            callbackURL: '/auth/google/callback',
        });
    }

    // returns your user
    async validate(accessToken: string, refreshToken: string, profile: Profile) {
        return await this.users.findOrCreateFromGoogle(profile);
    }
}
```

Then use its name in `@Auth()`: a name that is not a registered strategy is looked up in passport.

```ts
@Controller('auth/google')
export class GoogleController {
    constructor(private readonly jwt: JwtStrategy<User>) {}

    // redirects to Google
    @Get()
    @Auth({ strategies: { google: { scope: ['email', 'profile'] } } })
    login() {}

    // Google redirects back here
    @Get('callback')
    @Auth({ strategies: { google: {} }, required: true })
    callback(@CurrentUser() user: User) {
        return { token: this.jwt.signUser(user, { expiresIn: '1h' }) };
    }
}
```

- The guard logs in the user returned by passport: no passport serializer is needed. Add `session: true` to store it in the [session](Sessions) instead of returning a token.
- A strategy that redirects ends the request: the handler is not called.
- The user is stored and loaded with the auth provider of the `default` namespace (see [Users](Auth-Providers)).

passport is optional: an application that only uses the built-in strategies does not install it.

---

**Previous:** [Scopes and roles](Scopes) · **Next:** [GraphQL, websockets, microservices](Transports)
