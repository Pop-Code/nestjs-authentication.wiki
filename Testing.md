# Testing

The code of this page runs in the test suite of the library ([testing.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/e2e/testing.e2e.spec.ts)).

## End-to-end tests with a real token

Create the application with the real `AuthModule`, and sign a token for a test user:

```ts
const module = await Test.createTestingModule({ imports: [AppModule] }).compile();
const app = await module.createNestApplication().init();

const token = app.get(JwtStrategy).signUser(user);

await request(app.getHttpServer()).get('/orders').set('Authorization', `Bearer ${token}`).expect(200);
await request(app.getHttpServer()).get('/orders').expect(401);
```

The user must exist for the [auth provider](Auth-Providers): create it in the test database, or use a `MemoryUserProvider` in the test module.

## Replace a strategy

Register a fake strategy with the name of the real one: it replaces it. Here, the `x-test-user` header logs a user in:

```ts
const fakeJwt: AuthStrategy = {
    name: 'jwt',
    authenticate: async ({ request }) =>
        request.headers['x-test-user'] === 'john' ? { user: john, namespace: 'default' } : undefined,
};

@Module({
    imports: [AppModule, AuthModule.registerStrategies([{ provide: 'FAKE_JWT', useValue: fakeJwt }])],
})
class TestModule {}

await request(app.getHttpServer()).get('/orders').set('x-test-user', 'john').expect(200);
```

Add `scopes: [...]` to the result to test the [scopes](Scopes).

## Unit tests of services

A service that uses the `AuthContextService` runs as a user with `runWithAuthContext()`:

```ts
const orders = new OrderService(new AuthContextService<User>());

const order = runWithAuthContext({ user: john, strategy: 'test', transport: 'test' }, () => orders.create('book'));
expect(order.owner).toBe(john.email);

expect(() => orders.create('book')).toThrow('Unauthorized'); // no user
```

---

**Previous:** [The current user](Auth-Context) · **Next:** [Configuration](Configuration)
