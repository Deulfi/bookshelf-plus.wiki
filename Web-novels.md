# Web novels

Bookshelf+ can fetch web novels as EPUBs from a separate
[lightnovel-crawler (lncrawl)](https://github.com/lncrawl/lightnovel-crawler) server and keep them
updated.

## Setup

1. Run lncrawl in server mode. Its own container is simplest; `lncrawl server` works otherwise.
2. Point Bookshelf+ at it with these settings in `.env`:
   - `BOOKSHELF_LNCRAWL_URL` — the lncrawl server's address.
   - `BOOKSHELF_LNCRAWL_USERNAME` and `BOOKSHELF_LNCRAWL_PASSWORD` — an lncrawl account to sign in
     as; its admin account works.
   - `BOOKSHELF_LNCRAWL_VERIFY_TLS` — set to `false` for a self-signed certificate.

A **Web novels** tab then appears. Paste a novel's URL and lncrawl crawls it in the background while
the tab shows progress; when it finishes, the EPUB lands in your library like any upload. A
**Check for new chapters** button re-fetches it later, and *Replace file* keeps your reading
position across the new version (see [Library folders](Library-folders)).

To keep a book you already have up to date, use *Link web source* on its page: Bookshelf+ finds the
novel on the source, fetches the chapters and replaces the book's file, keeping your position. A
failed or canceled fetch has a **Try again** button, which continues where lncrawl stopped.

## Notes

- Bookshelf+ only talks to lncrawl's REST API — it does no scraping itself, and the Web novels tab
  stays hidden until `BOOKSHELF_LNCRAWL_URL` is set.
- This is for personal use. lncrawl's sources are third-party sites that change and break, so some
  fetches will fail and show an error you can retry.
- Sources behind Cloudflare: if lncrawl runs as a container on Proxmox, it can use a
  FlareSolverr-compatible service instead of its built-in browser; see
  [lncrawl and FlareSolverr](lncrawl-and-FlareSolverr).
