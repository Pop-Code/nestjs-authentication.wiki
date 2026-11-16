# Testing

How to test the routes and the services of an application that uses the library. The code runs in [testing.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/testing.e2e.spec.ts).

## Test a route with a real token

Start the real application, create a user, and sign a token for it with the `JwtStrategy`:

```ts
// orders.e2e.spec.ts
import { INestApplication } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import { JwtStrategy } from 'nestjs-authentication';
import request from 'supertest';

import { AppModule } from '../src/app.module';
import { UsersService } from '../src/users/users.service';

describe('GET /orders', () => {
    let app: INestApplication;
    let token: string;

    beforeAll(async () => {
        const module = await Test.createTestingModule({ imports: [AppModule] }).compile();
        app = await module.createNestApplication().init();
        const user = await app.get(UsersService).register('john@example.com', 'secret');
        token = app.get(JwtStrategy).signUser(user);
    });
    afterAll(async () => await app.close());

    it('returns the orders of the user', async () => {
        await request(app.getHttpServer())
            .get('/orders')
            .set('Authorization', `Bearer ${token}`)
            .expect(200)
            .expect({ owner: 'john@example.com' });
    });

    it('rejects a request without token', async () => {
        await request(app.getHttpServer()).get('/orders').expect(401);
    });
});
```

This tests everything, including how your users are loaded. In tests, a cheaper scrypt makes the passwords fast to hash: `new ScryptEncryptor({ cost: 2 ** 10 })`.

## Replace a strategy

When creating users is slow or complex, replace the `jwt` strategy with a fake one: a strategy registered with the name of a built-in one replaces it. Here, the `x-test-user` header logs a user in:

```ts
// orders.e2e.spec.ts
import { AuthModule, AuthStrategy } from 'nestjs-authentication';

import { User } from '../src/users/user';

const john = new User('1', 'john@example.com', '');

const fakeJwt: AuthStrategy<User> = {
    name: 'jwt',
    authenticate: async ({ request }) =>
        request.headers['x-test-user'] === 'john' ? { user: john, scopes: ['orders:read'] } : undefined,
};

const module = await Test.createTestingModule({
    imports: [AppModule, AuthModule.registerStrategies([{ provide: 'FAKE_JWT', useValue: fakeJwt }])],
}).compile();
const app = await module.createNestApplication().init();

await request(app.getHttpServer()).get('/orders').set('x-test-user', 'john').expect(200);
```

Change the `scopes` of the fake result to test the [scopes](Scopes) of your routes.

## Test a service that reads the current user

A service that uses the `AuthContextService` (see [The current user](Auth-Context)) runs as a user with `runWithAuthContext()`; no application needed:

```ts
// orders/orders.service.ts
import { Injectable } from '@nestjs/common';
import { AuthContextService } from 'nestjs-authentication';

import { User } from '../users/user';

@Injectable()
export class OrdersService {
    constructor(private readonly auth: AuthContextService<User>) {}

    create(item: string) {
        return { item, owner: this.auth.getUserOrFail().email };
    }
}
```

```ts
// orders.service.spec.ts
import { AuthContextService, runWithAuthContext } from 'nestjs-authentication';

import { OrdersService } from '../src/orders/orders.service';
import { User } from '../src/users/user';

describe('OrdersService', () => {
    const john = new User('1', 'john@example.com', '');
    const orders = new OrdersService(new AuthContextService<User>());

    it('creates an order for the current user', () => {
        const order = runWithAuthContext({ user: john, strategy: 'test', transport: 'test' }, () =>
            orders.create('book'),
        );
        expect(order).toEqual({ item: 'book', owner: 'john@example.com' });
    });

    it('fails without a user', () => {
        expect(() => orders.create('book')).toThrow('Unauthorized');
    });
});
```

---

**Previous:** [The current user](Auth-Context) · **Next:** [Configuration](Configuration)
