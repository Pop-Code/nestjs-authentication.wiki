# Encryptor

The encryptor checks the passwords: `AuthMemoryUserProvider` uses it on login, and you use it to store the passwords. It is provided with the `ENCRYPTOR` token, and injected with `@InjectEncryptor()`:

```ts
@Injectable()
export class UserService {
    constructor(@InjectEncryptor() private readonly encryptor: IEncryptor) {}

    async create(email: string, password: string) {
        return await this.users.insert({ email, passwordEncrypted: await this.encryptor.encrypt(password) });
    }
}
```

## The default encryptor

With the `encrypt` option, the module provides `Encryptor`: aes-256-ctr with a fixed key and iv (hex strings, 32 and 16 bytes). The same password always gives the same value.

```ts
AuthModule.forRoot({ encrypt: { key: process.env.AUTH_KEY, iv: process.env.AUTH_IV } });
```

It is the `ENCRYPTOR` unless the `encryptor` option is set, and it is always available with the `Encryptor` class.

For new applications, prefer a password hashing algorithm (bcrypt, scrypt, argon2): passwords encrypted with a fixed key can be decrypted by anyone who has the key.

## Your own encryptor

Implement `IEncryptor`:

- `encrypt(value)`: returns the value to store (may be async)
- `compare(value, encrypted)` (optional, may be async): returns `true` if the password matches the stored value. Required for salted hashes, which give a different value each time. Without it, the password is encrypted and compared with the stored value in constant time.

```ts
import * as argon2 from 'argon2';
import { IEncryptor } from 'nestjs-authentication';

export class Argon2Encryptor implements IEncryptor {
    encrypt(value: string) {
        return argon2.hash(value);
    }

    compare(value: string, encrypted: string) {
        return argon2.verify(encrypted, value);
    }
}
```

Give an instance, or a class, with the `encryptor` option:

```ts
AuthModule.forRoot({ encryptor: new Argon2Encryptor() });

// a class is instantiated by NestJS: its dependencies are injected
AuthModule.forRootAsync({
    imports: [ConfigModule],
    useFactory: () => ({ encryptor: PepperedArgon2Encryptor }),
});
```

The dependencies of an encryptor class are resolved in the AuthModule: they must be provided by a global module, or by the `imports` of `forRootAsync()`.

Then give the `ENCRYPTOR` to your auth providers:

```ts
AuthModule.registerAuthProviders([
    {
        provide: 'USER_AUTH_PROVIDER',
        inject: [ENCRYPTOR, UserRepository],
        useFactory: (encryptor: IEncryptor, users: UserRepository) =>
            new AuthMemoryUserProvider<User>('default', users, encryptor),
    },
]);
```

Each auth provider takes its own encryptor, so a namespace can use another one (e.g. while migrating the passwords of a legacy user base).
