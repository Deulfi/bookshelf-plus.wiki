# Readest and BookOrbit

Apps that support KOReader's progress sync use the same address and login as KOReader; in Readest,
look for *KOReader Sync* in a book's menu. Positions are shared with the
[web reader](Web-reader) too.

## BookOrbit integration

Readest can also sync through its *BookOrbit* integration, and Bookshelf+ understands the progress
and reading-statistics parts of BookOrbit's API. In Readest's integration settings add a BookOrbit
server with your Bookshelf+ address (no path, for example `http://192.168.1.10:8080`), your username
and your password, and turn on:

- **Sync progress** — your reading position, shared with KOReader and the web reader.
- **Sync stats** — Readest's reading time, which then shows in the statistics and under *Reading
  sessions* on a book's page, with the device name you gave Readest.

You can leave *Sync notes* and *Sync book states* on or off — Bookshelf+ has no BookOrbit highlight,
bookmark or reading-status sync, so they do nothing here; turning them off just stops Readest from
logging a failed sync for them.

## Running both KOReader Sync and BookOrbit

With BookOrbit's *Sync progress* on you do not also need *KOReader Sync* for the same book; it would
only send the position a second time. That does no harm: a progress sync just overwrites the one
saved position (newest wins) and never creates a reading-session or log entry, so running both
cannot clutter your session history.
