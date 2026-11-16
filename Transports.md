# GraphQL, websockets, microservices

The same guard and the same strategies work on every transport. A **transport** turns the execution context into the request the strategies read (`headers`, `query`, `body`, `session`):

| Transport | Context                                      | Where the credentials come from                                                                                            |
| --------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `http`    | controllers (express, fastify)               | the request                                                                                                                |
| `graphql` | resolvers: queries, mutations, subscriptions | `context.req` / `context.request` / `context.reply.request`; for subscriptions, the upgrade request and `connectionParams` |
| `ws`      | gateways (socket.io, ws)                     | the handshake: headers, cookies, session, query, `auth.token`                                                              |
| `rpc`     | microservices (message and event patterns)   | the message metadata: gRPC `Metadata`, NATS headers, Kafka / RabbitMQ headers, or `data.headers`                           |

The user is set on that request, so all the guards, decorators and resolvers of the same request, operation, connection or message share it.

## http (express, fastify)

Nothing to do, with express or fastify. For [sessions](Sessions), use express-session (express), @fastify/session or @fastify/secure-session (fastify).

## GraphQL

Return the request from the context factory, and for subscriptions `connectionParams` and `extra`:

```ts
GraphQLModule.forRoot<ApolloDriverConfig>({
    driver: ApolloDriver,
    autoSchemaFile: true,
    subscriptions: { 'graphql-ws': true },
    context: ({ req, res, connectionParams, extra }) => ({ req, res, connectionParams, extra }),
});
```

```ts
@Resolver()
export class MeResolver {
    @Query(() => User)
    @Auth({ strategies: { jwt: {} }, required: true })
    me(@CurrentUser() user: User) {
        return user;
    }

    @Subscription(() => Notification)
    @Auth({ strategies: { jwt: {} }, required: true })
    notifications(@CurrentUser() user: User) {
        return this.pubSub.asyncIterableIterator(`notifications.${user.id}`);
    }
}
```

The client sends the token in the connection params:

```ts
createClient({ url: 'ws://localhost:3000/graphql', connectionParams: { authorization: `Bearer ${token}` } });
```

`authorization`, `Authorization`, `authToken` and `token` are read (`Bearer` is added if the value has no scheme), and `connectionParams.headers` are added to the headers. The cookies and the session of the upgrade request are available too.

## Websockets

### socket.io

```ts
@WebSocketGateway()
export class EventsGateway {
    @SubscribeMessage('me')
    @Auth({ strategies: { jwt: {} }, required: true })
    me(@CurrentUser() user: User) {
        return user;
    }
}
```

The client sends the token in `auth` (or an `Authorization` header):

```ts
io('http://localhost:3000', { auth: { token } });
```

For `fromSession`, share the session middleware with socket.io:

```ts
const app = await NestFactory.create(AppModule);
const sessionMiddleware = session({ secret, resave: false, saveUninitialized: false });
app.use(sessionMiddleware);
// in a custom IoAdapter: server.engine.use(sessionMiddleware)
```

### ws

The ws adapter does not keep the upgrade request. Give it to the transport when the client connects:

```ts
@WebSocketGateway()
export class EventsGateway implements OnGatewayConnection {
    handleConnection(client: WebSocket, request: IncomingMessage) {
        WsAuthTransport.setRequest(client, request);
    }
}
```

The guard runs on each message; the request is built once per connection.

## Microservices

```ts
@MessagePattern('orders.list')
@Auth({ strategies: { jwt: {} }, required: true, exceptionFactory: unauthorized() })
list(@CurrentUser() user: User) {}
```

The client sends the token in the metadata of its transporter (gRPC `Metadata`, NATS / Kafka / RabbitMQ headers), or, for TCP, Redis and MQTT, in `data.headers`:

```ts
client.send('orders.list', { headers: { authorization: `Bearer ${token}` }, page: 1 });
```

## Errors

When a `required` request is not authenticated, NestJS throws a 403, converted for the transport (`WsException`, `RpcException`, GraphQL error). Use `exceptionFactory` for another error, e.g. `unauthorized()` for a 401 (see [Protect routes](Guard#errors)).

## Your own transport

Implement `AuthTransport` and register it:

```ts
const queueTransport: AuthTransport = {
    name: 'queue',
    supports: (context) => context.getType<string>() === 'queue',
    getRequest: (context) => ({ headers: { authorization: context.getArgByIndex(0).metadata.token } }),
};

AuthModule.forRoot({ transports: [queueTransport] });
// or for one route: @Auth({ strategies: { jwt: {} }, transports: [queueTransport] })
```

`getRequest()` must return the same object for the same request: cache it (see `RequestCache`).

---

**Previous:** [Strategies](Strategies) · **Next:** [The current user](Auth-Context)
