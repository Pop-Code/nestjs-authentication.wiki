# WebSockets

The decorators protect the message handlers of your gateways. The examples use the `defaults` of the [Getting started](Getting-Started) app (a token, else 401). A WebSocket connection is authenticated with the credentials of its handshake (the token, the cookies); then each message is checked.

The code runs in [websockets-socketio.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/websockets-socketio.e2e.spec.ts) and [websockets-ws.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/websockets-ws.e2e.spec.ts).

## socket.io

NestJS uses socket.io by default (`@nestjs/platform-socket.io`).

```ts
// chat.gateway.ts
import { MessageBody, SubscribeMessage, WebSocketGateway } from '@nestjs/websockets';
import { Auth, CurrentUser, RequireScopes } from 'nestjs-authentication';

import { User } from './users/user';

@WebSocketGateway()
export class ChatGateway {
    @SubscribeMessage('message')
    @Auth()
    @RequireScopes('chat:write')
    message(@CurrentUser() user: User, @MessageBody() text: string) {
        return { from: user.email, text };
    }
}
```

The client sends the token in `auth`, when it connects. `token` is the token it got from your login route (`POST /auth/login` in [Getting started](Getting-Started)):

```ts
// the client
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000', { auth: { token } });

socket.emit('message', 'hi', (response) => console.log(response)); // { from: 'john@example.com', text: 'hi' }
socket.on('exception', (error) => console.error(error)); // { status: 401, message: 'Unauthorized' }
```

- `auth.token` (or `auth.authorization`) is read as the token; `Bearer` is added when it has none. An `Authorization` header of the handshake works too (server side clients).
- A rejected message gets an `exception` event: `{ status: 401, message: 'Unauthorized' }`, or `{ status: 403, message: 'Insufficient scope' }`. The connection stays open.

### Sessions

To use the [session](Sessions) of the user (`fromSession: true`), give the session middleware to socket.io, in a custom adapter (this adapter is the standard socket.io setup; it is not run in the tests of the library):

```ts
// session-io.adapter.ts
import { INestApplicationContext } from '@nestjs/common';
import { IoAdapter } from '@nestjs/platform-socket.io';
import { RequestHandler } from 'express';
import { Server, ServerOptions } from 'socket.io';

export class SessionIoAdapter extends IoAdapter {
    constructor(
        app: INestApplicationContext,
        private readonly session: RequestHandler,
    ) {
        super(app);
    }

    createIOServer(port: number, options?: ServerOptions): Server {
        const server: Server = super.createIOServer(port, options);
        server.engine.use(this.session);
        return server;
    }
}
```

```ts
// main.ts
import { NestFactory } from '@nestjs/core';
import session from 'express-session';

import { AppModule } from './app.module';
import { SessionIoAdapter } from './session-io.adapter';

const app = await NestFactory.create(AppModule);
const sessionMiddleware = session({ secret: process.env.SESSION_SECRET, resave: false, saveUninitialized: false });
app.use(sessionMiddleware); // the http routes
app.useWebSocketAdapter(new SessionIoAdapter(app, sessionMiddleware)); // the socket.io connections
await app.listen(3000);
```

## ws

With the `ws` adapter (`@nestjs/platform-ws`), give the upgrade request to the library when a client connects: the adapter does not keep it.

```ts
// main.ts
import { NestFactory } from '@nestjs/core';
import { WsAdapter } from '@nestjs/platform-ws';

import { AppModule } from './app.module';

const app = await NestFactory.create(AppModule);
app.useWebSocketAdapter(new WsAdapter(app));
await app.listen(3000);
```

```ts
// events.gateway.ts
import { OnGatewayConnection, SubscribeMessage, WebSocketGateway } from '@nestjs/websockets';
import { IncomingMessage } from 'http';
import { Auth, CurrentUser, WsAuthTransport } from 'nestjs-authentication';
import { WebSocket } from 'ws';

import { User } from './users/user';

@WebSocketGateway({ path: '/events' })
export class EventsGateway implements OnGatewayConnection {
    // called when a client connects: keeps its headers, query and cookies for the guard
    handleConnection(client: WebSocket, request: IncomingMessage) {
        WsAuthTransport.setRequest(client, request);
    }

    @SubscribeMessage('profile')
    @Auth()
    profile(@CurrentUser() user: User) {
        return { event: 'profile', data: { email: user.email } };
    }
}
```

A browser cannot set the headers of a WebSocket. Read the token from the query string too:

```ts
// app.module.ts
import { AuthModule, ExtractJwt } from 'nestjs-authentication';

AuthModule.forRoot({
    jwt: {
        secretOrKey: process.env.JWT_SECRET,
        algorithms: ['HS256'],
        jwtFromRequest: ExtractJwt.fromExtractors([
            ExtractJwt.fromAuthHeaderAsBearerToken(), // server side clients
            ExtractJwt.fromUrlQueryParameter('access_token'), // browsers
        ]),
    },
});
```

```ts
// the client (browser); token: the token returned by your login route
const socket = new WebSocket(`ws://localhost:3000/events?access_token=${token}`);
socket.onopen = () => socket.send(JSON.stringify({ event: 'profile', data: {} }));
socket.onmessage = (message) => console.log(JSON.parse(message.data));
// { event: 'profile', data: { email: 'john@example.com' } }
// or, without a valid token: { event: 'exception', data: { status: 401, message: 'Unauthorized' } }
```

A token in a URL can end up in the logs of proxies: prefer short-lived tokens for WebSockets.

## When is the token checked?

The connection is open as soon as the handshake succeeds; the guard checks each message, with the credentials of the handshake. A token that expires while the connection is open rejects the next messages: the client reconnects with a new token.

---

**Previous:** [GraphQL](GraphQL) · **Next:** [Microservices](Microservices)
