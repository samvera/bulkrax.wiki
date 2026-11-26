A CSV export holds the metadata of the exported records, one row per record, laid out so it can be imported again. This page explains what is in the export, how files and relationships appear, and how to use an export for a round trip. To create an export, see [Exporters User Interface](Exporters-User-Interface).

**On this page**

* [What the ZIP contains](#what-the-zip-contains)
* [The CSV](#the-csv)
  * [Fields with several values](#fields-with-several-values)
  * [Relationships](#relationships)
  * [Files](#files)
  * [Generated metadata and thumbnails](#generated-metadata-and-thumbnails)
* [Round tripping](#round-tripping)

# What the ZIP contains

Every export is a ZIP file, whether or not it includes files. It contains:

* A CSV of the metadata.
* A `files` folder with the records' files, for a **Metadata and Files** export.

A large export is split into several ZIPs of up to 1,000 records each, each with its own CSV and files.

# The CSV

* The first columns are `id`, `source_identifier` and `model`. The `model` column holds the repository's own name for each type, which may differ from the name you imported with (for example `GenericWorkResource` instead of `GenericWork`, and `Hyrax::FileSet` for file sets).
* There is one row for each work, collection and file set in the export: works first, then collections, then file sets.
* Columns are named as in your repository's field mappings, so they match the column names used for import.

## Fields with several values

A field with several values is written to numbered columns, such as `creator_1` and `creator_2`. If your administrator has set the field to join its values, they appear in one cell separated by ` | ` instead.

## Relationships

Each row lists its parents and children in numbered `parents_1`, `children_1` columns, using repository ids. Collections and works point to each other this way, and works point to their file sets.

## Files

Files are listed on the **file set rows**, in `file_1` columns. Work rows do not list files. In a **Metadata and Files** export, each file is in the `files` folder under a name that starts with the file set's id, so files with the same name do not collide. The extension comes from the file's detected type and can differ from the original (a `.txt` file may be exported as `.text`); the `file_1` column always matches the exported name.

A file set's row has no `source_identifier` unless it was imported as a file set row with one.

A file that was imported from a URL (`remote_files`) is exported like any other file; the original URL is not kept.

## Generated metadata and thumbnails

**Include Generated Metadata?** adds fields the system sets, such as creation and modification dates. **Include Thumbnails?** adds `thumbnail_file` columns on work rows and puts the thumbnails in the `files` folder. Neither kind of column can be imported again, so remove them before using the CSV for a round trip.

# Round tripping

A round trip changes many records at once: export them, edit the CSV, and import it again. Because the export includes each record's `id` and `source_identifier`, each row updates the record it came from instead of creating a new one.

1. Export the records as CSV. Choose **Metadata and Files** if any rows will need their files.
2. Edit the CSV. Do not change `id` or `source_identifier`.
3. Remove what you are not changing, and any generated metadata or thumbnail columns:
   * To change only work metadata, delete the collection rows and file set rows.
   * If you exported **Metadata Only**, delete the file set rows or empty their `file` columns, because their files are not in the ZIP.
4. Import the edited CSV, or the ZIP with the edited CSV in it. See [Importers User Interface](Importers-User-Interface).

What a row changes, and how to clear fields and delete records, is explained in [Interacting with Metadata](Interacting-with-Metadata). A few rules to remember:

* An empty cell clears that field; a removed column leaves the field as it is.
* An import adds a record to the parents in its row, but never removes it from a collection. Remove memberships in the repository.
* To add a work to an existing collection, put the collection's id in the work's `parents` column.
