# Auth providers

Three pieces load and check a user:

| Piece             | Interface       | Its job                                                            | Who writes it                                            |
| ----------------- | --------------- | ------------------------------------------------------------------ | -------------------------------------------------------- |
| **Auth provider** | `IAuthProvider` | loads the users of one **namespace** from credentials or a payload | `AuthMemoryUserProvider`, or yours                       |
| **User provider** | `IUserProvider` | finds a user in your storage: `findOne(query)`                     | you (your repository), or `MemoryUserProvider`           |
| **Encryptor**     | `IEncryptor`    | checks the passwords                                               | `ScryptEncryptor`, or yours (see [Encryptor](Encryptor)) |

The [strategies](Strategies) call the auth provider of the namespace through `AuthService.loadUser(data)`.

## Namespaces

Each auth provider has a name, its **namespace** (`getName()`). Use several to load users, admins and api clients from different sources. The namespace of a request is:

- on login (`emailpassword`): the `namespace` query parameter or body field
- with a session or a token: the `namespace` property of the payload (what `authSerialize()` returns)
- `default` when there is none (`DEFAULT_NAMESPACE`)

An unknown namespace returns a 404 on login. In a session, the user is logged out.

## Register auth providers

`AuthModule.registerAuthProviders()` provides the auth providers and registers them in the `AuthService`. It takes any NestJS provider (class, value, factory or existing), and the modules that provide their dependencies:

```ts
AuthModule.registerAuthProviders(
    [
        {
            provide: 'USER_AUTH_PROVIDER',
            inject: [ENCRYPTOR, UserRepository],
            useFactory: (encryptor: IEncryptor, users: UserRepository) =>
                new AuthMemoryUserProvider<User>('default', users, encryptor),
        },
        AdminAuthProvider, // a class, its dependencies are injected
    ],
    [UserModule], // provides UserRepository
);
```

Call it in any module, as many times as needed. A provider with the same name replaces the previous one.

## Email and password users: AuthMemoryUserProvider

Despite its name, `AuthMemoryUserProvider` does not keep the users in memory: it is the auth provider for users with an email and a password, **stored wherever your user provider reads them**. The users implement `MemoryUser`:

```ts
export class User implements MemoryUser {
    _id: string;
    email: string;
    passwordEncrypted: string; // await encryptor.encrypt(password)

    authSerialize() {
        return { _id: this._id, namespace: 'default' };
    }
}
```

```ts
new AuthMemoryUserProvider<User>('default', userRepository, encryptor);
```

What it does:

| When                    | Data it receives                                            | `findOne()` query     | Password check |
| ----------------------- | ----------------------------------------------------------- | --------------------- | -------------- |
| login (`emailpassword`) | `{ email, password, namespace }`                            | `{ email, password }` | yes            |
| session                 | the session payload, e.g. `{ _id, namespace }`              | the same object       | no             |
| token (`jwt`)           | the token payload: `{ _id, namespace, iat, exp, scope... }` | the same object       | no             |

- With an `_id`, the query is the whole data. Without one, it is `{ email, password }`.
- The password is checked against `user.passwordEncrypted` with the encryptor (`compare()`, else `encrypt()` and a constant time comparison). If the encryptor says the stored value needs a rehash (see [Encryptor](Encryptor#migrate-the-stored-passwords)), it calls `updatePassword()` on the user provider.

### Your user provider

Your repository implements `IUserProvider`. Read only `_id` or `email` from the query:

```ts
@Injectable()
export class UserRepository implements IUserProvider<User> {
    async findOne(query: Record<string, unknown>): Promise<User | undefined> {
        if (query._id !== undefined) {
            return await this.findById(String(query._id));
        }
        if (typeof query.email === 'string') {
            return await this.findByEmail(query.email);
        }
        return undefined;
    }

    // optional: stores a password hashed again (MigratingEncryptor)
    async updatePassword(user: User, passwordEncrypted: string): Promise<void> {
        await this.users.updateOne({ _id: user._id }, { $set: { passwordEncrypted } });
    }
}
```

> **Never pass the query to your database as is.** On login it contains the password **in clear text**, and with a token, its claims (`iat`, `exp`...): a `users.findOne(query)` would match on them, and could log the password.

### MemoryUserProvider: users in memory

`MemoryUserProvider` is a user provider that keeps the users in a `Map`, for tests, prototypes and a few static users. It finds them by `_id`, or by `email`:

```ts
const users = new MemoryUserProvider<User>().registerUser(john).registerUser(jane);
users.removeUser(jane);

new AuthMemoryUserProvider<User>('default', users, encryptor);
```

## Your own auth provider

For users without an email and a password (api clients, users of an external directory...), implement `IAuthProvider`:

```ts
@Injectable()
export class ApiClientAuthProvider implements IAuthProvider<ApiClient> {
    constructor(private readonly clients: ApiClientRepository) {}

    getName() {
        return 'api';
    }

    // returns the client, or undefined (the authentication fails)
    async loadUser(data: Record<string, any>) {
        const client = data._id !== undefined ? await this.clients.findById(data._id) : undefined;
        return client?.enabled ? client : undefined;
    }
}
```

Or extend `AuthProvider`, which splits `loadUser()` in two: `createUserQuery(data)` builds the query of the user provider, and `userChecker(data, user)` checks the user it found.

`loadUser()` returns the user, or `undefined` when there is none or the credentials are wrong: the strategy fails, and the guard rejects the request if it is `required`.

Load a user yourself with the `AuthService`:

```ts
const user = await authService.loadUser({ _id: '1', namespace: 'admin' });
```
