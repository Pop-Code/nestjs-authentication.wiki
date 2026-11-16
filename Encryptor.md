# Passwords

The **encryptor** hashes the passwords when you create a user, and checks them on login. Configure it once, in the module, and inject it with `@InjectEncryptor()` (the `ENCRYPTOR` token).

## Scrypt (recommended)

`ScryptEncryptor` hashes with scrypt, built in Node.js (no dependency), with a random salt per password:

```ts
AuthModule.forRoot({ encryptor: new ScryptEncryptor() });
```

```ts
@Injectable()
export class UsersService {
    constructor(@InjectEncryptor() private readonly encryptor: IEncryptor) {}

    async register(email: string, password: string) {
        return await this.users.insert({ email, passwordHash: await this.encryptor.encrypt(password) });
    }
}
```

A hash looks like `$scrypt$ln=16,r=8,p=1$<salt>$<hash>`: it stores its parameters, so you can raise them later: the old hashes are still verified, and re-hashed on login if the auth provider has `updatePasswordHash`.

| Option            | Default            |
| ----------------- | ------------------ |
| `cost`            | `2 ** 16` (64 MiB) |
| `blockSize`       | `8`                |
| `parallelization` | `1`                |
| `saltLength`      | `16` bytes         |
| `keyLength`       | `32` bytes         |

## bcrypt, argon2, your own

Implement `IEncryptor`:

```ts
import * as argon2 from 'argon2';
import { IEncryptor } from 'nestjs-authentication';

export class Argon2Encryptor implements IEncryptor {
    encrypt(password: string) {
        return argon2.hash(password);
    }

    compare(password: string, hash: string) {
        return argon2.verify(hash, password);
    }
}

AuthModule.forRoot({ encryptor: new Argon2Encryptor() });
```

| Method                    | Required | Description                                                                                        |
| ------------------------- | -------- | -------------------------------------------------------------------------------------------------- |
| `encrypt(password)`       | yes      | returns the hash to store (may be async)                                                           |
| `compare(password, hash)` | no       | `true` if they match (may be async). Needed for salted hashes; without it, `encrypt()` is compared |
| `canVerify(hash)`         | no       | `true` if it can check this hash (used by `MigratingEncryptor`)                                    |
| `needsRehash(hash)`       | no       | `true` if the hash should be computed again                                                        |

The `encryptor` option also takes a class: NestJS creates it and injects its dependencies (from a global module, or the `imports` of `forRootAsync()`).

## Migrate the stored passwords

`MigratingEncryptor` moves the stored hashes to a new algorithm, one user at a time, when they log in:

```ts
AuthModule.forRoot({
    // scrypt for the new hashes; the 0.4 encryptor (its key and iv) reads the old values
    encryptor: new MigratingEncryptor(new ScryptEncryptor(), [new Encryptor({ key, iv })]),
});
```

- new passwords are hashed with scrypt
- a stored value is checked with the encryptor that can read it
- after a successful login with an old value, the password is hashed with scrypt and stored with the `updatePasswordHash` function of the [auth provider](Auth-Providers)

The users who never log in keep their old value: after a while, ask them to reset their password, then remove the legacy encryptor.

## The 0.4 encryptor

`Encryptor` (the `encrypt: { key, iv }` option) encrypts with aes-256-ctr and a fixed key and iv. It is kept for the applications upgrading from 0.4, but it is not a password hash: anyone with the key can decrypt all the passwords, and equal passwords give equal values. Migrate to scrypt as shown above.

---

**Previous:** [Users](Auth-Providers) · **Next:** [Tokens (JWT)](JWT)
