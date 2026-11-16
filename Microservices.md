# Microservices

The decorators protect the message and event handlers of your microservices (`@MessagePattern`, `@EventPattern`). The client sends the token with the message; the microservice verifies it like an http request.

The code runs with the TCP transporter in [microservices.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/microservices.e2e.spec.ts).

## 1. Protect the handlers

```ts
// orders.controller.ts (in the microservice)
import { Controller } from '@nestjs/common';
import { MessagePattern, Payload } from '@nestjs/microservices';
import { Auth, CurrentUser } from 'nestjs-authentication';

import { User } from './users/user';

@Controller()
export class OrdersMessagesController {
    @MessagePattern('orders.list')
    @Auth()
    list(@CurrentUser() user: User, @Payload() data: { page: number }) {
        return { owner: user.email, page: data.page, orders: [] };
    }
}
```

## 2. Start the microservice

A **standalone** microservice needs nothing more:

```ts
// main.ts
import { NestFactory } from '@nestjs/core';
import { MicroserviceOptions, Transport } from '@nestjs/microservices';

const app = await NestFactory.createMicroservice<MicroserviceOptions>(AppModule, {
    transport: Transport.TCP,
    options: { port: 4000 },
});
await app.listen();
```

A **hybrid** application (http + microservice in the same app) must pass `inheritAppConfig: true`:

```ts
// main.ts
const app = await NestFactory.create(AppModule);
app.connectMicroservice({ transport: Transport.TCP, options: { port: 4000 } }, { inheritAppConfig: true });
await app.startAllMicroservices();
await app.listen(3000);
```

> **Without `inheritAppConfig: true`, the handlers of a hybrid application are not protected.** NestJS does not give the global guard of the `AuthModule` to the microservices it connects: `@Auth()` does nothing, and the handlers run without a user.

## 3. Send the token

The client puts the token in the message. With the TCP, Redis and MQTT transporters, in `headers`, next to the data:

```ts
// the client (another service)
import { ClientProxy } from '@nestjs/microservices';
import { firstValueFrom } from 'rxjs';

const orders = await firstValueFrom(
    client.send('orders.list', { headers: { authorization: `Bearer ${token}` }, page: 1 }),
);
// { owner: 'john@example.com', page: 1, orders: [] }
```

Without a valid token, the call fails with the error of the guard:

```ts
await firstValueFrom(client.send('orders.list', { page: 1 }));
// rejects with { status: 401, message: 'Unauthorized' }
```

The other transporters have their own headers: the guard reads them.

| Transporter      | Where the token goes                                            |
| ---------------- | --------------------------------------------------------------- |
| TCP, Redis, MQTT | `headers.authorization` in the data                             |
| gRPC             | the `authorization` key of the `Metadata`                       |
| NATS             | the `authorization` header of the message (`NatsRecordBuilder`) |
| Kafka            | the `authorization` header of the message                       |
| RabbitMQ         | the `authorization` header of the message properties            |

The TCP transporter is the one run in the tests; the others are covered by unit tests of the header reading.

## Which token?

A service that calls another one on behalf of a user forwards the token of the user: the called service knows who acts. A service that acts on its own (a job, a sync) uses its own credentials: a token signed for it, or an [API key](Custom-Strategies).

---

**Previous:** [WebSockets](WebSockets) · **Next:** [The current user](Auth-Context)
