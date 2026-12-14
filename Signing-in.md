# Signing in

`BOOKSHELF_AUTH` picks how the web UI signs people in.

- **`password`** (default): the login page, with accounts made on the setup page, by an
  administrator or with the command line. With `BOOKSHELF_ALLOW_REGISTRATION=true`, people can also
  use *Register* in KOReader once the first account exists.
- **`none`**: single-user mode without a login. Everyone who can reach Bookshelf+ uses the first
  administrator's account (created as `admin` on first start). Only use it on a home network or
  behind a proxy that asks for a login.
- **`header`**: a reverse proxy signs people in (for example Authelia, Authentik or oauth2-proxy,
  which also covers OIDC and single sign-on) and sends the username in `BOOKSHELF_AUTH_HEADER`.

## How header mode maps users to accounts

The header does **not** carry one fixed username. The proxy puts the **currently signed-in user's**
name in it on **every request**, so different users send different values, and Bookshelf+ reads the
header fresh on each request.

Bookshelf+ then looks that name up:

- **The account already exists** → you are signed in as it. The header name is the account key, so
  keep it stable in your proxy (use the login name, not a display name that can change).
- **No such account** → it is created on first visit, with a random password you never use. The
  very first account created this way becomes an administrator, just like the one made on the setup
  page.

There is no separate password for these users; the proxy is the only thing that proves who they
are. (Devices still need a password — see below.)

## Example with Authelia

Authelia's forward-auth endpoint returns the signed-in user in response headers — `Remote-User`,
and alongside it `Remote-Groups`, `Remote-Name` and `Remote-Email`. Your reverse proxy (nginx,
Traefik, Caddy, …) copies those onto the request it forwards to Bookshelf+. With the default
`BOOKSHELF_AUTH_HEADER=Remote-User`, the request Bookshelf+ receives looks like:

```http
GET / HTTP/1.1
Host: books.example.com
Remote-User: alice
Remote-Groups: admins,users
Remote-Name: Alice Example
Remote-Email: alice@example.com
```

Bookshelf+ reads only `Remote-User` (so it signs in `alice`); the other headers are ignored. If your
proxy or IdP uses a different header name — Authentik's `X-authentik-username`, oauth2-proxy's
`X-Forwarded-User`, and so on — set `BOOKSHELF_AUTH_HEADER` to match.

The proxy must be configured to perform the forward-auth and inject the header; see your proxy's and
Authelia's own documentation for that part.

## Trusting the header

Set `BOOKSHELF_AUTH_PROXIES` to the proxy's IP or network (for example `172.16.0.0/12`) so nobody
else can send the header. Bookshelf+ doesn't start in `header` mode without it. A request that
carries `BOOKSHELF_AUTH_HEADER` from any other address is rejected with **403**, so a client on the
network can't just send `Remote-User: admin` and walk in. If your own proxy is rejected, the error
page names the address to add. Don't publish the port of Bookshelf+ past the proxy, so every request
really does come through it.

## Devices and proxy pass-through

KOReader sync, OPDS and WebDAV always sign in with a username and password, because devices can't
use a proxy's login page. In `none` and `header` mode set that password under
*Settings → Device password*, and let the proxy pass `/users`, `/syncs`, `/healthcheck`, `/opds`
and `/webdav` through without its own login, plus `/api/v1/koreader` for Readest's BookOrbit
integration. If browsers can't install Bookshelf+ as an app, let `/manifest.webmanifest`, `/sw.js`
and `/static/icons/` through as well.

After five wrong passwords within ten minutes, a device (or browser) has to wait up to ten minutes
before it can try that username again. Behind a proxy, Bookshelf+ has to know the visitor's real
address for this: see [Behind a reverse proxy](Deployment-and-updates#behind-a-reverse-proxy).

Both `none` and `header` mode refuse form posts started by other websites, since no login cookie
protects them.
