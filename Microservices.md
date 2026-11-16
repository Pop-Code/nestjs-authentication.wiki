# Microservices

The decorators protect the message and event handlers of your microservices (`@MessagePattern`, `@EventPattern`). The client sends the token with the message; the microservice verifies it like an http request.

The code runs with the TCP transporter, with the API and the microservice as two separate applications, in [microservices.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/microservices.e2e.spec.ts).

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

A **standalone** microservice (its own process) needs nothing more:

```ts
// orders/main.ts
import { NestFactory } from '@nestjs/core';
import { MicroserviceOptions, Transport } from '@nestjs/microservices';

import { OrdersModule } from './orders.module'; // AuthModule + OrdersMessagesController

const app = await NestFactory.createMicroservice<MicroserviceOptions>(OrdersModule, {
    transport: Transport.TCP,
    options: { port: 4000 },
});
await app.listen();
```

A **hybrid** application (http and a microservice in the same app) must pass `inheritAppConfig: true`:

```ts
// main.ts
import { NestFactory } from '@nestjs/core';
import { Transport } from '@nestjs/microservices';

import { AppModule } from './app.module';

const app = await NestFactory.create(AppModule);
app.connectMicroservice({ transport: Transport.TCP, options: { port: 4000 } }, { inheritAppConfig: true });
await app.startAllMicroservices();
await app.listen(3000);
```

> **Without `inheritAppConfig: true`, the handlers of a hybrid application are not protected.** NestJS does not give the global guard of the `AuthModule` to the microservices it connects: `@Auth()` does nothing, and the handlers run without a user.

The microservice verifies the tokens like the API: it needs the same `jwt` options (the same secret or key), and its auth provider must find the users (the same database).

## 3. Call it with the token of the user

Here, an API receives the requests of the users, and asks the orders microservice. It forwards the token of the user, so the microservice knows who asks.

The API declares a client of the microservice with `ClientsModule`:

```ts
// api/api.module.ts
import { Module } from '@nestjs/common';
import { ClientsModule, Transport } from '@nestjs/microservices';

import { ApiOrdersController } from './orders.controller';
import { OrdersClient } from './orders.client';

@Module({
    imports: [
        // AuthModule.forRoot(...), as in Getting started: the API checks the token too
        ClientsModule.register([
            { name: 'ORDERS_SERVICE', transport: Transport.TCP, options: { host: 'localhost', port: 4000 } },
        ]),
    ],
    controllers: [ApiOrdersController],
    providers: [OrdersClient],
})
export class ApiModule {}
```

A service wraps the calls. With the TCP, Redis and MQTT transporters, the token goes in `headers`, next to the data of the message:

```ts
// api/orders.client.ts
import { Inject, Injectable } from '@nestjs/common';
import { ClientProxy } from '@nestjs/microservices';
import { firstValueFrom } from 'rxjs';

@Injectable()
export class OrdersClient {
    // the client registered as ORDERS_SERVICE in ClientsModule
    constructor(@Inject('ORDERS_SERVICE') private readonly client: ClientProxy) {}

    list(authorization: string, page: number) {
        return firstValueFrom(this.client.send('orders.list', { headers: { authorization }, page }));
    }
}
```

The http route reads the `Authorization` header of the user, and gives it to the client:

```ts
// api/orders.controller.ts
import { Controller, Get, Headers, Query } from '@nestjs/common';
import { Auth } from 'nestjs-authentication';

import { OrdersClient } from './orders.client';

@Controller('orders')
export class ApiOrdersController {
    constructor(private readonly orders: OrdersClient) {}

    @Get()
    @Auth()
    list(@Headers('authorization') authorization: string, @Query('page') page = '1') {
        return this.orders.list(authorization, Number(page));
    }
}
```

```bash
curl 'localhost:3000/orders?page=2' -H "authorization: Bearer $TOKEN"
# 200 {"owner":"john@example.com","page":2,"orders":[]}  (the answer of the microservice)
```

When the token is missing or not valid, the microservice rejects the message, and the promise of `client.send()` rejects with:

```json
{ "status": 401, "message": "Unauthorized" }
```

The other transporters carry headers in their own way; the guard reads them:

| Transporter      | Where the token goes                                 |
| ---------------- | ---------------------------------------------------- |
| TCP, Redis, MQTT | `headers.authorization` in the data (above)          |
| gRPC             | the `authorization` key of the `Metadata`            |
| NATS             | the `authorization` header of the message            |
| Kafka            | the `authorization` header of the message            |
| RabbitMQ         | the `authorization` header of the message properties |

The TCP transporter is the one run in the tests; for the others, the reading of the headers is covered by unit tests. To read the token from another place of the message, write a [custom transport](Custom-Transports).

## Which token?

A service that calls another one on behalf of a user forwards the token of the user: the called service knows who acts. A service that acts on its own (a job, a sync) uses its own credentials: a token signed for it, or an [API key](Custom-Strategies).

---

**Previous:** [WebSockets](WebSockets) · **Next:** [Custom transports](Custom-Transports)
