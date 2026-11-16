# JWT

## Configure

The `jwt` option enables the `jwt` strategy ([passport-jwt](https://github.com/mikenicholson/passport-jwt)). It takes the passport-jwt options, except `passReqToCallback`:

```ts
AuthModule.forRoot({
    jwt: {
        secretOrKey: process.env.JWT_SECRET,
        jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
        algorithms: ['HS256'],
        issuer: 'my-app',
    },
});
```

The strategy verifies the token, then loads the user of the payload with `AuthService.loadUser(payload)`, i.e. with the auth provider of `payload.namespace` (`default` if not set). The `scope` (space separated), `scp` or `scopes` claim gives the [scopes](Scopes) of the request.

Override `validate(payload)` in a subclass to load the user another way.

## Sign a token

`JwtStrategy.sign(payload, secret?, options?)` signs with [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken). The secret defaults to the `secretOrKey` option:

```ts
@Controller('auth')
export class AuthController {
    constructor(private readonly jwt: JwtStrategy) {}

    @Post('token')
    @UseGuards(new AuthGuard({ strategies: { emailpassword: {} }, required: true }))
    token(@Req() req: Request) {
        const user = req.user as User;
        return { token: this.jwt.sign(user.authSerialize(), undefined, { expiresIn: '1h', issuer: 'my-app' }) };
    }
}
```

With `secretOrKeyProvider` (no `secretOrKey`), pass the key to `sign()`.

## Protect a route

```ts
@UseGuards(new AuthGuard({ strategies: { jwt: {} }, required: true }))
```

An invalid, expired or unknown user token returns 403 when `required`. Add `session: true` to the strategy options to also store the user in the session.
