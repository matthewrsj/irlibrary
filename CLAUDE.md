# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

irlibrary is a small PHP + MySQL web app that catalogs a personal library (publications, genres, publication types, awards). It was originally deployed at `http://web.engr.oregonstate.edu/~johnsma8/irlibrary` — that URL is still hardcoded in the post-handler redirects.

There is no build system, package manager, or test suite. Development is "edit a `.php` file and reload the page against a PHP + MySQL server."

## Running locally

1. Create a MySQL database and apply `create_tables.sql` to it.
2. Create `connectdb.php` (gitignored) defining `$dbhost`, `$dbuser`, `$dbpass`, `$dbname`. Every page that talks to the DB does `include('connectdb.php')`, so these variables must be in scope.
3. Serve the directory with any PHP-capable webserver (e.g. `php -S localhost:8000`).

The `.gitignore` only excludes `connectdb.php`; no other generated files are expected.

## Architecture

The app follows a flat "page = file" structure with no router, framework, templating engine, or shared DB layer. Each request hits a `.php` file directly.

- **Shared chrome**: `header.php` (opens `<html>`, includes `connectdb.php`, renders the Bootstrap 3 navbar) and `footer.php` are included at the top/bottom of every user-facing page.
- **Display pages** (`index.php`, `searchdisplay.php`) open their own `mysql_connect` handle, run a query, and echo rows inline with interpolated HTML.
- **Form pages** (`add_publication.php`, `add_genre.php`, `add_award.php`, `add_pub_type.php`, `del_publication.php`, `search.php`) render a `<form action="..._post.php" method="POST">`.
- **POST handlers** (`publication_post.php`, `genre_post.php`, `award_post.php`, `pub_type_post.php`, `publication_del.php`) open a `mysqli` connection, run the INSERT/DELETE, and `header('Location: .../irlibrary')` back to the index. Errors are echoed inline.

Two DB APIs are used inconsistently in the same codebase: the legacy `mysql_*` functions (display pages, form-rendering queries) and `mysqli` OO style (POST handlers). Both rely on the same `$dbhost/$dbuser/$dbpass/$dbname` globals from `connectdb.php`.

### Schema (`create_tables.sql`)

- `pub_type(id, type_name)` and `genre(id, genre_name)` are simple lookup tables.
- `publication(id, pub_name, author, year_published, pub_type→pub_type.id, pub_genre→genre.id)` is the main entity.
- `award(id, award_name, award_genre→genre.id)` defines awards.
- `pub_award(pid→publication.id, aid→award.id)` is the many-to-many join. Note that deleting a publication requires deleting its `pub_award` rows first (see `publication_del.php`), since there is no `ON DELETE CASCADE`.

Lookups between publications and awards are done by `pub_name` / `award_name` string match (e.g. `publication_post.php` subselects `SELECT id FROM publication WHERE pub_name=... LIMIT 1`), so those names are effectively treated as unique even though only `pub_type.type_name`, `genre.genre_name`, and `award.award_name` carry `UNIQUE` constraints.

## Known issues to be aware of when editing

These are pervasive enough that touching almost any file puts you next to one — call them out or fix them when relevant rather than mirroring the existing style into new code:

- **SQL injection**: every POST handler and `searchdisplay.php` interpolates `$_POST[...]` directly into the query string. No prepared statements are used anywhere.
- **Deprecated API**: `mysql_*` functions were removed in PHP 7. The display pages will not run on a modern PHP without being ported to `mysqli` or PDO.
- **Hardcoded redirect host**: POST handlers redirect to `http://web.engr.oregonstate.edu/~johnsma8/irlibrary`. Any new environment needs these URLs updated (or replaced with a relative redirect).
- **CDN assets over HTTP**: `header.php` loads Bootstrap/jQuery over `http://`, which modern browsers will block as mixed content on an HTTPS page.
