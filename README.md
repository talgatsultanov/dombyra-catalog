# dombyra-catalog
Kui catalog for the Dombyra app

## Layout

- `catalog.json`: the list of published kuis. `format` is the file format version; each kui has an `id`, `title`, `version` and the `file` that holds it.
- `kuis/<id>.json`: one kui each, in the kui studio's format.

The app downloads `catalog.json` when it opens and fetches only kuis whose `version` changed. To update a kui, replace its file and raise its `version` by 1. To remove a kui, delete its entry from `catalog.json`.
