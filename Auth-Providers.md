# Users

The strategies read credentials (an email and a password, a token, a session). An **auth provider** turns them into a user: it finds the user with your functions, and checks the password. Your users keep their own shape.

## Email and password users

`EmailPasswordAuthProvider` handles the users who log in with an email and a password. Give it the functions that find and read your users:

```ts
AuthModule.registerAuthProviders(
    [
        {
            provide: 'USERS_AUTH_PROVIDER',
            inject: [ENCRYPTOR, UserRepository],
            useFactory: (encryptor: IEncryptor, users: UserRepository) =>
                new EmailPasswordAuthProvider<UserEntity>({
                    encryptor,
                    findById: (id) => users.findOneBy({ id }),
                    findByEmail: (email) => users.findOneBy({ email }),
                    getId: (user) => user.id,
                    getPasswordHash: (user) => user.passwordHash,
                    // optional: stores a new hash when the encryptor says the old one is outdated
                    updatePasswordHash: (user, passwordHash) => users.update(user.id, { passwordHash }),
                }),
        },
    ],
    [UserModule], // the modules that provide the dependencies (UserRepository)
);
```

| Option               | Description                                                                                    | Default                                       |
| -------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `encryptor`          | checks the passwords: inject `ENCRYPTOR`, see [Passwords](Encryptor)                           | required                                      |
| `findById`           | returns the user of an id (a token or a session), or `undefined`                               | required                                      |
| `findByEmail`        | returns the user of an email (a login), or `undefined`                                         | required                                      |
| `getId`              | returns the id of a user, stored in the tokens and the sessions                                | `user._id ?? user.id`                         |
| `getPasswordHash`    | returns the stored hash of a user                                                              | `user.passwordEncrypted ?? user.passwordHash` |
| `updatePasswordHash` | stores a new hash (see [Migrate the stored passwords](Encryptor#migrate-the-stored-passwords)) | none                                          |
| `namespace`          | the namespace of these users, see below                                                        | `default`                                     |

What happens:

| Request                      | Your function called | Then                                                    |
| ---------------------------- | -------------------- | ------------------------------------------------------- |
| login: `{ email, password }` | `findByEmail(email)` | the password is checked against `getPasswordHash(user)` |
| a token or a session         | `findById(sub)`      | none: the token or the session was already verified     |

The tokens and the sessions store `{ sub: getId(user), namespace }`. The ids are stored as JSON: an `ObjectId` comes back as a string.

## Namespaces

Each auth provider has a **namespace**. Use several to have users and admins in different tables, or different rules:

```ts
AuthModule.registerAuthProviders(
    [
        {
            provide: 'USERS_AUTH_PROVIDER',
            inject: [ENCRYPTOR, UsersService],
            useFactory: (encryptor: IEncryptor, users: UsersService) =>
                new EmailPasswordAuthProvider<User>({
                    encryptor,
                    findById: (id) => users.findById(id),
                    findByEmail: (email) => users.findByEmail(email),
                }),
        },
        {
            provide: 'ADMINS_AUTH_PROVIDER',
            inject: [ENCRYPTOR, AdminsService],
            useFactory: (encryptor: IEncryptor, admins: AdminsService) =>
                new EmailPasswordAuthProvider<Admin>({
                    namespace: 'admin',
                    encryptor,
                    findById: (id) => admins.findById(id),
                    findByEmail: (email) => admins.findByEmail(email),
                }),
        },
    ],
    [UsersModule, AdminsModule],
);
```

The namespace of a request is:

- on login: the `namespace` query parameter or body field (`POST /auth/login?namespace=admin`)
- with a token or a session: the `namespace` of its payload (set when it was created)
- `default` when there is none

An unknown namespace returns a 404 on login. In a session, the user is logged out. `@CurrentAuth()` gives the namespace of the request.

## Users in memory

`MemoryUserProvider` keeps users in a `Map`: for tests, prototypes and a few static users. It has `findById()` and `findByEmail()`, and reads your users with accessors:

```ts
const users = new MemoryUserProvider<Account>({ getId: (a) => a.uuid, getEmail: (a) => a.login });
users.registerUser(account);

new EmailPasswordAuthProvider<Account>({
    encryptor,
    findById: (id) => users.findById(id),
    findByEmail: (email) => users.findByEmail(email),
    getId: (a) => a.uuid,
    getPasswordHash: (a) => a.hash,
});
```

## Other users: your own auth provider

For users without a password (API clients, users of an external directory...), implement `IAuthProvider`:

```ts
@Injectable()
export class ApiClientAuthProvider implements IAuthProvider<ApiClient> {
    constructor(private readonly clients: ApiClientRepository) {}

    getName() {
        return 'api';
    }

    // a token or a session payload: returns the client, or undefined
    async loadUser(payload: Record<string, any>) {
        const client = await this.clients.findById(payload.sub);
        return client?.enabled ? client : undefined;
    }

    // what tokens and sessions store for a client
    serializeUser(client: ApiClient) {
        return { sub: client.id, namespace: 'api' };
    }
}
```

`loadUser()` returns the user, or `undefined` (the authentication fails). `serializeUser()` is needed to store the user in a session or sign a token with `signUser()`. If your users implement `authSerialize()`, it is used instead.

Load or serialize a user yourself with the `AuthService`:

```ts
const user = await authService.loadUser({ sub: '42', namespace: 'admin' });
const payload = authService.serializeUser(user, 'admin'); // { sub: '42', namespace: 'admin' }
```

---

**Previous:** [Protect routes](Guard) · **Next:** [Passwords](Encryptor)
