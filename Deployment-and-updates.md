# Deployment and updates

The [README](https://github.com/Deulfi/bookshelf-plus) covers the normal Docker Compose setup. This
page collects the extras.

## Image tags and pre-releases

`:latest` is the newest release. Pin a version with `image: ghcr.io/deulfi/bookshelf:0.4` (or
`:0.4.14`) instead. Test builds are published as pre-releases (`:0.4.15-beta.1` and `:beta`) and
never move `:latest`. The repository is now called `bookshelf-plus`, but the image kept its name.

## Behind a reverse proxy

Bookshelf+ gets a visitor's address, and whether they use HTTPS, from the proxy's
`X-Forwarded-For` and `X-Forwarded-Proto` headers. This works without any setting if the proxy has a
private address, as in Docker or a home network. If it has another one, for example in Tailscale's
network, add that in `.env`:

```
BOOKSHELF_FORWARDED_ALLOW_IPS=127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,fc00::/7,100.64.0.0/10
```

Otherwise the addresses under *Settings* start with `http://`, and wrong passwords typed by someone
else can lock you out for up to ten minutes.

Up to 0.4.12 the default was `*`, which trusts every address. If your `.env` still has that, remove
the line: with it, anyone can get around the limit on wrong passwords.

[Signing in](Signing-in) explains how to let the proxy handle the login.

## Database backups

Before an update changes the database, Bookshelf+ copies it to `/data/backups/`. Delete old copies
there whenever you like.

## Proxmox VE

Proxmox VE (9.1 and newer) can pull the same image as an LXC template
(*CT Templates → Pull from OCI Registry*); keep `/data` on a mount point so it survives replacing
the container.

## Upgrading from 0.3.1 or older

The update to 0.3.1 deleted reading progress, reading time, "Send to e-reader" marks and reader
settings (a migration bug, fixed in 0.3.2); books came back through the library scan. KOReader and
Readest restore their positions on the next sync.
