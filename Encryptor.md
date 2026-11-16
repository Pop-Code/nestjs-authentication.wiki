# Passwords

The **encryptor** hashes a password when you create a user, and checks it when the user logs in. You configure it once in the module; your code gets it with `@InjectEncryptor()`.

The code runs in [passwords.e2e.spec.ts](https://github.com/Pop-Code/nestjs-authentication/blob/master/test/docs/passwords.e2e.spec.ts).

## Scrypt (recommended)

`ScryptEncryptor` uses scrypt, built in Node.js: no dependency to install. Each password gets a random salt.

```ts
// app.module.ts
import { AuthModule, ScryptEncryptor } from 'nestjs-authentication';

AuthModule.forRoot({ encryptor: new ScryptEncryptor() });
```

Hash the password when you create a user:

```ts
// users/users.service.ts
import { Injectable } from '@nestjs/common';
import { randomUUID } from 'crypto';
import { IEncryptor, InjectEncryptor } from 'nestjs-authentication';

import { User } from './user';

@Injectable()
export class UsersService {
    private readonly users = new Map<string, User>(); // your database

    constructor(@InjectEncryptor() private readonly encryptor: IEncryptor) {}

    async register(email: string, password: string): Promise<User> {
        const passwordHash = await this.encryptor.encrypt(password);
        // passwordHash: '$scrypt$ln=16,r=8,p=1$<salt>$<hash>'
        const user = new User(randomUUID(), email, passwordHash);
        this.users.set(user.id, user);
        return user;
    }
}
```

On login, the [auth provider](Auth-Providers) checks the password against this hash: you have nothing else to write.

The hash stores its parameters (`ln=16,r=8,p=1`): you can make scrypt stronger later, and the old hashes keep working.

| Option            | Default            | Meaning                           |
| ----------------- | ------------------ | --------------------------------- |
| `cost`            | `2 ** 16` (64 MiB) | CPU and memory cost, a power of 2 |
| `blockSize`       | `8`                |                                   |
| `parallelization` | `1`                |                                   |
| `saltLength`      | `16` bytes         |                                   |
| `keyLength`       | `32` bytes         | the length of the hash            |

In tests, a lower cost makes the hashing fast: `new ScryptEncryptor({ cost: 2 ** 10 })`.

## bcrypt, argon2, or your own

Implement `IEncryptor`. With [argon2](https://github.com/ranisalt/node-argon2):

```ts
// argon2.encryptor.ts
import * as argon2 from 'argon2';
import { IEncryptor } from 'nestjs-authentication';

export class Argon2Encryptor implements IEncryptor {
    encrypt(password: string): Promise<string> {
        return argon2.hash(password);
    }

    compare(password: string, hash: string): Promise<boolean> {
        return argon2.verify(hash, password);
    }
}
```

```ts
// app.module.ts
AuthModule.forRoot({ encryptor: new Argon2Encryptor() });
```

| Method                    | Required | Description                                                                       |
| ------------------------- | -------- | --------------------------------------------------------------------------------- |
| `encrypt(password)`       | yes      | returns the hash to store (may return a promise)                                  |
| `compare(password, hash)` | no       | returns `true` if they match. Required for salted hashes (bcrypt, argon2, scrypt) |
| `canVerify(hash)`         | no       | returns `true` if this encryptor can check this hash (used when migrating)        |
| `needsRehash(hash)`       | no       | returns `true` if the hash should be computed again (outdated algorithm or cost)  |

The `encryptor` option also takes a class: NestJS creates it and injects its dependencies (they must come from a global module, or from the `imports` of `forRootAsync()`).

## Migrate the stored passwords

To move from one algorithm to another without asking the users to reset their password, use `MigratingEncryptor`. Each user is migrated when they log in:

```ts
// app.module.ts
import { AuthModule, Encryptor, MigratingEncryptor, ScryptEncryptor } from 'nestjs-authentication';

AuthModule.forRoot({
    encryptor: new MigratingEncryptor(
        new ScryptEncryptor(), // the new hashes
        [new Encryptor({ key: process.env.OLD_KEY, iv: process.env.OLD_IV })], // reads the old hashes
    ),
});
```

1. A new password is hashed with scrypt.
2. On login, the stored hash is checked with the encryptor that can read it.
3. If it was an old hash, the password is hashed with scrypt, and stored with the `updatePasswordHash` function of the [auth provider](Auth-Providers) (it must be set).

The users who never log in keep their old hash. After some months, ask them to reset their password, and remove the old encryptor.

`Encryptor` is the aes-256-ctr encryptor of the older versions (the `encrypt: { key, iv }` module option). It is not a password hash: anyone with the key can decrypt every password. Only use it to read old values.

---

**Previous:** [Users](Auth-Providers) · **Next:** [Tokens (JWT)](JWT)
