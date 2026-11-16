# GraphQL

The decorators protect resolvers like controllers: queries, mutations, and subscriptions over WebSockets. This page uses Apollo; the code runs in [graphql.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/graphql.e2e.spec.ts).

## 1. Give the request to the resolvers

The guard reads the request from the GraphQL context. Return it from the `context` function, with the connection of the subscriptions:

```ts
// app.module.ts
import { ApolloDriver, ApolloDriverConfig } from '@nestjs/apollo';
import { Module } from '@nestjs/common';
import { GraphQLModule } from '@nestjs/graphql';

import { ProfileResolver } from './profile.resolver';

@Module({
    imports: [
        // AuthModule.forRoot(...), as in Getting started
        GraphQLModule.forRoot<ApolloDriverConfig>({
            driver: ApolloDriver,
            autoSchemaFile: true,
            subscriptions: { 'graphql-ws': true },
            // req, res: the queries and mutations; connectionParams, extra: the subscriptions
            context: ({ req, res, connectionParams, extra }) => ({ req, res, connectionParams, extra }),
        }),
    ],
    providers: [ProfileResolver],
})
export class AppModule {}
```

## 2. Protect the resolvers

```ts
// profile.resolver.ts
import { Field, ID, ObjectType, Query, Resolver, Subscription } from '@nestjs/graphql';
import { Auth, CurrentUser, Public, RequireScopes } from 'nestjs-authentication';

import { User } from './users/user';

@ObjectType()
export class Profile {
    @Field(() => ID)
    id: string;

    @Field()
    email: string;
}

@Resolver(() => Profile)
export class ProfileResolver {
    @Query(() => Profile)
    @Auth()
    me(@CurrentUser() user: User): Profile {
        return { id: user.id, email: user.email };
    }

    @Query(() => String)
    @Public()
    hello(@CurrentUser() user?: User): string {
        return user ? `Hello ${user.email}` : 'Hello guest';
    }

    @Query(() => [String])
    @Auth()
    @RequireScopes('orders:read')
    orders(): string[] {
        return ['order-1'];
    }

    @Subscription(() => Profile, { resolve: (profile: Profile) => profile })
    @Auth()
    async *profileChanged(@CurrentUser() user: User): AsyncGenerator<Profile> {
        yield { id: user.id, email: user.email };
    }
}
```

## 3. Send the token

Queries and mutations send the token in the `Authorization` header, like any http request:

```bash
curl localhost:3000/graphql -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' \
     -d '{"query":"{ me { id email } }"}'
# {"data":{"me":{"id":"0b6c...","email":"john@example.com"}}}
```

Subscriptions send it in the **connection params**, once, when the WebSocket opens. `token` is the token the client got from your login route (`POST /auth/login` in [Getting started](Getting-Started)):

```ts
// the client
import { createClient } from 'graphql-ws';

const client = createClient({
    url: 'ws://localhost:3000/graphql',
    connectionParams: { authorization: `Bearer ${token}` },
});

client.subscribe(
    { query: 'subscription { profileChanged { email } }' },
    { next: (result) => console.log(result.data), error: console.error, complete: () => undefined },
);
```

The guard reads `authorization` (or `Authorization`, `authToken`, `token`) from the connection params; `Bearer` is added when the value has none. `connectionParams.headers` are read too, and the cookies and session of the WebSocket upgrade request.

## Errors

A rejected operation returns a GraphQL error, not an http error: the http status stays 200.

```json
{
    "errors": [{ "message": "Unauthorized", "extensions": { "code": "UNAUTHENTICATED" } }],
    "data": null
}
```

| Situation                         | `message`            | `extensions.code` |
| --------------------------------- | -------------------- | ----------------- |
| no valid token (`unauthorized()`) | `Unauthorized`       | `UNAUTHENTICATED` |
| no valid token (default)          | `Forbidden resource` | `FORBIDDEN`       |
| a missing scope                   | `Insufficient scope` | `FORBIDDEN`       |

## Other drivers

With Mercurius or Yoga, return the request in the context the same way: the guard reads `context.req`, `context.request`, or `context.reply.request`.

---

**Previous:** [Scopes and roles](Scopes) · **Next:** [WebSockets](WebSockets)
