# Documents

## The organization's documents

An organization keeps pages in its documents space: guides, procedures, notes. People and their
Dozals read, write and search the same pages. Each page is markdown, can sit inside another page
like a folder, and keeps every saved version.

- See what exists: `list-documents` (the whole tree, or one folder with `--parent-id`, `root` for
  the top level). Find a page by its words: `search-documents --q "<words>"` (accents don't matter,
  small title typos are forgiven, title matches come first).
- Read a page: `get-document --document-id <id>`. A long page reads in parts with `--from` and
  `--length`; `total_length` says how long it is. The answer's `version` is what an edit needs.
- Write a page: `create-document --title "<title>" --markdown "<text>"` (add `--parent-id` to put it
  inside another page).
- Change a page with `edit-document --document-id <id> --base-version <version you read>` and one of:
  `--old "<exact text>" --new "<replacement>"` (the old text must appear exactly once; the refusal
  says how many times it did), `--append-under "<heading>" --text "<text>"`, or `--markdown` for the
  whole new text. `--title` renames. If someone saved since you read it, the edit is refused with
  the current version: read again and repeat the change.
- Move a page: `move-document --document-id <id> --parent-id <new parent or null>`.
- Delete a page and everything under it: `delete-document`; bring them back with `restore-document`.
- History: `list-document-versions` shows every saved version and who saved it (a person, a key or
  a Dozal and its run); `get-document-version` reads one; `restore-document-version --version <n>
  --base-version <current>` puts it back as a new version.
- Files on a page (pictures, PDFs, spreadsheets, text files): `hand-over-file` uploads the file and gives a `file_id`.
  Then `attach-document-file --document-id <id> --file-id <file_id>` adds it last.
  With `--position <n>` it replaces the file at that position: the old file comes off the page,
  but it is not deleted from the organization's files.
  `list-document-attachments` shows a page's files in order; `get-document-attachment-file` returns
  one file's bytes; `remove-document-attachment --attachment-id <id>` takes it off the page,
  and it is not deleted from the organization's files either.
