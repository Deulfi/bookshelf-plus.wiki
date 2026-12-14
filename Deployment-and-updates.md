# Deployment and updates

The [README](https://github.com/Deulfi/bookshelf-plus) covers the normal Docker Compose setup. This
page collects the extras.

## Image tags and pre-releases

`:latest` is the newest release. Pin a version with `image: ghcr.io/deulfi/bookshelf:0.4` (or
`:0.4.8`) instead. Test builds are published as pre-releases (`:0.4.9-beta.1` and `:beta`) and never
move `:latest`.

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
