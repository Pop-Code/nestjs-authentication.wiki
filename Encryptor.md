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

It is kept for compatibility, but it is not a password hash: a fixed key and iv leak the length and the common prefixes of the passwords, and anyone with the key can decrypt them all. Use `ScryptEncryptor`, and `MigratingEncryptor` to migrate the stored passwords.

## ScryptEncryptor (recommended)

A password hash built in Node.js (no dependency), with a random salt per password. The parameters are stored with the hash (`$scrypt$ln=16,r=8,p=1$<salt>$<hash>`), so you can raise them later: the old hashes are still verified and re-hashed on login.

```ts
AuthModule.forRoot({ encryptor: new ScryptEncryptor() });
// options: cost (default 2 ** 16, 64 MiB), blockSize (8), parallelization (1), saltLength (16), keyLength (32)
```

## Migrate the stored passwords

`MigratingEncryptor` hashes the new passwords with the current encryptor, verifies the stored values with the encryptor that can read them, and says the legacy ones need a rehash. After a successful login, `AuthMemoryUserProvider` stores the password again with the current encryptor, if your user provider implements `updatePassword()`:

```ts
AuthModule.forRoot({
    encrypt: { key, iv }, // still needed to read the legacy values
    encryptor: new MigratingEncryptor(new ScryptEncryptor(), [new Encryptor({ key, iv })])
});

@Injectable()
export class UserRepository implements IUserProvider<User> {
    async findOne(query: Record<string, unknown>) { ... }

    async updatePassword(user: User, passwordEncrypted: string) {
        await this.users.updateOne({ _id: user._id }, { $set: { passwordEncrypted } });
    }
}
```

The users who never log in again keep their legacy value: reset their passwords after a while, then remove the legacy encryptor.

## Your own encryptor

Implement `IEncryptor`:

- `encrypt(value)`: returns the value to store (may be async)
- `compare(value, encrypted)` (optional, may be async): returns `true` if the password matches the stored value. Required for salted hashes, which give a different value each time. Without it, the password is encrypted and compared with the stored value in constant time.
- `canVerify(encrypted)` (optional): `true` if it can check this stored value (used by `MigratingEncryptor`)
- `needsRehash(encrypted)` (optional): `true` if the stored value should be hashed again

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
