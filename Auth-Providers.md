# Auth providers

## Namespaces

Each auth provider handles the users of a **namespace**, its name (`getName()`). You can have users, admins and api clients in different sources:

- on login (`emailpassword`), the namespace is the `namespace` query parameter or body field
- in a session or a token, it is the `namespace` property of the payload (`authSerialize()`)
- `default` when there is none (`DEFAULT_NAMESPACE`)

An unknown namespace throws a `NotFoundException` (404) on login. In a session, the user is logged out.

## Register providers

`AuthModule.registerAuthProviders()` provides the auth providers and registers them in the `AuthService`. It takes any NestJS provider: class, value, factory or existing.

```ts
AuthModule.registerAuthProviders([
    // a class (its dependencies are injected)
    AdminAuthProvider,
    // a factory
    {
        provide: 'USER_AUTH_PROVIDER',
        inject: [ENCRYPTOR, UserRepository],
        useFactory: (encryptor: IEncryptor, users: UserRepository) =>
            new AuthMemoryUserProvider<User>('default', users, encryptor),
    },
]);
```

Call it in any module, as many times as needed. A provider with the same name replaces the previous one.

## AuthMemoryUserProvider

Handles `MemoryUser` users (`_id`, `email`, `passwordEncrypted`):

- the user provider is called with `{ ...payload }` when the data has an `_id` (session, token), else with `{ email, password }` (login)
- when the data has a `password`, it is checked with the encryptor (`compare()`, or `encrypt()` and a constant time comparison)

The user provider is any object with `findOne(query): Promise<User | undefined>` (`IUserProvider`), typically your repository:

```ts
@Injectable()
export class UserRepository implements IUserProvider<User> {
    async findOne(query: Record<string, unknown>) {
        if (query._id !== undefined) {
            return await this.findById(query._id as string);
        }
        return await this.findByEmail(query.email as string);
    }
}
```

`MemoryUserProvider` keeps the users in memory, for tests and prototypes:

```ts
const users = new MemoryUserProvider<User>().registerUser(john).registerUser(jane);
users.removeUser(jane);
```

## Your own provider

Implement `IAuthProvider` (`getName()` and `loadUser(data)`), or extend `AuthProvider`, which finds the user with a user provider and checks it:

```ts
type ApiKeyData = { apiKey?: string; _id?: string };

export class ApiClientAuthProvider extends AuthProvider<ApiClient, ApiKeyData> {
    constructor(clients: ApiClientRepository) {
        super('api', clients);
    }

    protected createUserQuery(data: ApiKeyData) {
        return data._id !== undefined ? { _id: data._id } : { apiKey: data.apiKey };
    }

    protected userChecker(data: ApiKeyData, client?: ApiClient) {
        return client?.enabled ? client : undefined;
    }
}
```

`loadUser()` returns the user, or `undefined` when there is none or the credentials are wrong (the strategy fails, the guard returns 403 if `required`).

Use the `AuthService` to load a user yourself:

```ts
const user = await authService.loadUser({ _id: '1', namespace: 'admin' });
```
