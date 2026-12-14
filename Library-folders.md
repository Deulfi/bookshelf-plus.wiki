# Library folders

Uploaded books get a folder of their own, following Audiobookshelf's
[directory structure](https://audiobookshelf.org/docs/documentation/libraries/book-library/directory-structure):

| Book | Stored as |
| --- | --- |
| In a series, with a number | `Author/Series/Vol 2 - Title/file.epub` |
| In a series, without a number | `Author/Series/Title/file.epub` |
| Not in a series | `Author/Title/file.epub` |
| Without an author | `Title/file.epub` |

`file.epub` is the name the book was uploaded with.

Editing a book's title, author or series moves its file to match. Files you copy in yourself stay
where you put them, in any layout, until you make such an edit. If the file can't be moved, for
example in a read-only folder, your edit is saved and the file stays where it is.

Without `BOOKSHELF_INGEST_DIR` every user has their own library folder, `<data dir>/books/<user id>/`
(`/data/books/<user id>/` in Docker). With it, all books live in that one shared folder. With a
shared folder only administrators can scan, and new files found there belong to the first
administrator.

## File naming

Administrators can change the layout under *Settings → File naming*, with a live preview. The
default pattern is `[{author}/][{series}/][Vol {seriesIndex} - ]{title}/{originalFilename}`:

- `{title}` is replaced by the book's value. Also available: `{author}`, `{series}`,
  `{seriesIndex}`, `{language}`, `{publisher}` and `{originalFilename}`.
- `{author|Unknown}` has a fallback for a missing value.
- `[ ]` is left out when a value inside it is missing.
- `/` starts a new folder. The extension is added by itself.

A new pattern applies to uploads and later edits. *Match existing books* lists the books that are
stored elsewhere and moves the ones you tick, together with covers and other files that belong to
them.

## Scans

Uploads go into the library folder, and files you copy there yourself are picked up by a scan:

- on startup,
- with the **Scan** button next to Upload,
- or automatically on an interval an administrator picks under *Settings → Library folders* (where
  administrators can also scan every user's folder at once).

A scan also removes entries whose file was deleted, and takes over files that were replaced by a
version of a different size (see below). Files uploaded by older versions under random names are
moved into this layout on the first scan.

### Skip rules

Scans skip every file and folder whose name starts with a dot (such as Syncthing's `.stfolder` and
`.stversions`) and names matching the patterns under *Settings → Library folders → Skip names* or in
`BOOKSHELF_SCAN_IGNORE`; both apply. Books already imported from a dot folder are removed from the
library on the next scan (their files are left alone); books that match a pattern stay.

## New versions of a book

KOReader, Readest and Bookshelf+ tell books apart by a hash of the file, so a new version (a web
novel with more chapters) is a different document to them. Use *Replace file* on the book's page, or
copy the new file over the old one in the library folder.

The book keeps its details and cover, and its reading position, web reader and Readest time and
sessions move to the new file; if a device already synced a newer position for the new file, that
one is kept. KOReader and Readest continue there once they open the new file, so download it to the
e-reader again (OPDS sync doesn't fetch it by itself). KOReader's own statistics keep the old file's
time separately, as KOReader does. Positions stay valid as long as chapters were added at the end. A
scan only notices a copied-over file when its size changed.
