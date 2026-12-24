# doc-problems

Canonical descriptions of the Problem Details types ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) that
vln-devsecops APIs return: infrastructure services, starting with the timestamp authority. Each type's URI is
`https://devsecops.vlinder.ca/problems/{slug}`, and this repository is what gets deployed there.

The rules come from the REST API design standard in `VlinderSoftware/doc-rest-guidance` (`ERR-9` to `ERR-13`), and
the generic types are seeded from its `problems/` directory.

## Rules

- **One file per type**, `problems/{slug}.md`. The slug is the last segment of the type URI.
- **Types are never renamed, removed or reused for another meaning** (`ERR-2`, `ERR-8`). A changed meaning is a new
  slug.
- **APIs hard-code the base `https://devsecops.vlinder.ca/problems/`** (`ERR-9`). It is a constant, not
  configuration.
- **Generic types are copied from the central set** in `VlinderSoftware/doc-rest-guidance/problems/`, keeping the slug,
  status, title, members and meaning, with a `used-by` list added (`ERR-13`). A change to one starts there.
- An API's own `en` catalogue (`/api/locales/en`) carries the same `title` and `description` as the file here,
  character for character (`ERR-11`).

## File format

As in the central set: YAML front matter with `title`, `status`, `description`, `members` and `used-by`, then a
longer explanation for people. Quote every front-matter value that contains `{{`.

## Publishing

A merge that changes `problems/` runs `cd_notify_site`, which asks
`vln-devsecops/devsecops.vlinder.ca` to rebuild its **dev** environment; the
site then fetches this repository's default branch and publishes each file
there. Prod, where the type URIs
`https://devsecops.vlinder.ca/problems/{slug}` live, is never deployed from
here: it picks up the newest problem types on its next deploy, which stays
a deliberate choice. The setup (a GitHub App used
only for that, installed only on the site repository) is in the site's
`doc/problem-types.md`.
