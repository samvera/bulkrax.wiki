This page explains how to lay out a CSV for import: which columns it needs, how to give a field several values, how to relate records to each other, and how to attach files. To run the import, see [Importers User Interface](Importers-User-Interface).

**On this page**

* [Required columns](#required-columns)
* [Other columns](#other-columns)
  * [Work type: the `model` column](#work-type-the-model-column)
  * [Several values in one field](#several-values-in-one-field)
* [Collections and relationships](#collections-and-relationships)
* [Files](#files)
  * [Attaching files to a work](#attaching-files-to-a-work)
  * [File sets: files with their own metadata](#file-sets-files-with-their-own-metadata)
  * [Files in a ZIP](#files-in-a-zip)
  * [Files already on the server](#files-already-on-the-server)
* [Updating and deleting records](#updating-and-deleting-records)
* [For administrators](#for-administrators)

The easiest starting point is the CSV template. Guided Import offers **Download a CSV template for your tenant**, and the advanced importer form offers **Generate CSV Import Template**. The template has one column for each field your repository accepts, and its second row explains each column, including whether it takes several values in one cell.

# Required columns

* **`source_identifier`**: a unique identifier for each row. Bulkrax uses it to recognize a record on later imports: if a record with this identifier already exists, the row updates it instead of creating a new one. Keep the same identifier for a record every time you import it. Your administrator may have given this column another name; see [Configuring Bulkrax: Source Identifier](Configuring-Bulkrax#source-identifier).
* **`title`**: every row needs a title, including rows that update an existing record.

Your repository may require other fields for some work types. Guided Import checks these for you.

A row with a blank `source_identifier` is not imported, unless your administrator has set Bulkrax to create identifiers for blank cells.

# Other columns

Any column whose header matches a field of the row's work type is imported, such as `creator`, `description` or `subject`. Headers are case-sensitive, so use the names exactly as the template shows them. Your administrator may also have given fields other column names; the template uses the names your repository accepts.

A column that matches no field is ignored. Guided Import lists such columns as warnings so you can check for typos.

## Work type: the `model` column

The `model` column says what each row creates: a work type such as `GenericWork` or `Image`, `Collection`, or `FileSet`. It is optional; a row without it uses the repository's default work type.

`FileSet` and `Collection` may also be written as `Hyrax::FileSet` and `CollectionResource`, in any capitalization.

## Several values in one field

There are two ways to give a field more than one value.

**Numbered columns** work for every field. Add a number to the column name for each value:

| source_identifier | title | creator_1 | creator_2 |
| --- | --- | --- | --- |
| work_1 | My Work | Smith, Jane | Jones, Ruth |

**One cell with a separator** works only for fields your administrator has set up to split. The template's explanation row says, for each column, whether it splits and on which characters. A field that is not set up to split keeps the whole cell as one value, so `Smith, Jane; Jones, Ruth` becomes a single creator.

# Collections and relationships

Each collection is a row of its own, with `model` set to `Collection`. To put a work or collection inside another record, give the other record's identifier in the `parents` column. You can use a `children` column instead, or both, to list a record's children.

| source_identifier | model | title | parents |
| --- | --- | --- | --- |
| collection_1 | Collection | First Collection | |
| work_1 | GenericWork | First Work | collection_1 |
| work_2 | GenericWork | Second Work | work_1 |
| work_3 | GenericWork | Third Work | collection_1 |

Here `work_1` and `work_3` belong to the collection, and `work_2` is a child of `work_1` only. Collections can also belong to other collections.

* A parent or child can be another row in the same CSV or a record already in the repository.
* To refer to a record already in the repository, use its `source_identifier` if Bulkrax imported it, or its id otherwise. A collection created through the repository's own forms has no `source_identifier`, so use its id.
* To give a row more than one parent, use numbered columns: `parents_1`, `parents_2`. A single `parents` cell holds one identifier unless your administrator has set it up to split.
* Relationships are made after the records themselves, a few minutes after the import's records are created.

An import adds relationships; it does not remove them. Leaving a `parents` cell blank does not take a record out of a collection. Remove it in the repository instead.

# Files

## Attaching files to a work

Name the files in a `file` column. Several files can go in numbered columns (`file_1`, `file_2`) or in one cell, separated by `|`, `;` or `:` unless your administrator has chosen other separators. Because `:` separates files by default, file names must not contain a colon. Avoid spaces in file names too.

Your administrator may have given the `file` column another name, such as `item`; the template shows the name your repository uses.

To attach a file from the web instead, put its URL in a `remote_files` column. Use one URL per cell, with numbered columns for more than one.

## File sets: files with their own metadata

To give a file its own title or other metadata, import it as a file set: a row with `model` set to `FileSet`, the file in its `file` column, and its work in `parents`.

| source_identifier | model | title | file | parents |
| --- | --- | --- | --- | --- |
| work_1 | GenericWork | My Work | | |
| file_set_1 | FileSet | Front cover | cover.jpg | work_1 |
| file_set_2 | FileSet | Back cover | back.jpg | work_1 |

* Give each file set row one file.
* A file set's parent must be a work. It can be a row in the same CSV or an existing work, by `source_identifier` or id.
* A file set row may use `remote_files` instead of `file`.

## Files in a ZIP

When you upload a ZIP, Bulkrax finds files this way:

* **A ZIP with the CSV inside it.** The CSV must be at the top of the ZIP, and it must be the only CSV there. Put the files beside it or inside a folder named `files`:

  ```
  metadata.csv              metadata.csv
  photo.jpg                 files/
  report.pdf                  photo.jpg
                              report.pdf
  ```

  Both layouts work, and the whole set may sit inside one folder. To make the ZIP on a Mac, select the CSV and the files (or the `files` folder), right-click, and choose **Compress**.
* **A CSV and a separate ZIP of files.** The ZIP holds only the files, at its top level or inside one folder.

In both cases:

* In the CSV, give only the file name (`photo.jpg`), not a folder path. Files inside other folders are not found.
* Spaces in file names are changed to underscores when the ZIP is unpacked. Leave spaces out of file names to avoid surprises.
* macOS adds hidden files (`__MACOSX`, `.DS_Store`) to ZIPs; Bulkrax ignores them.

## Files already on the server

If your administrator has placed the CSV on the server, the files must be in a folder named `files` beside it:

```
/imports/batch_1/metadata.csv
/imports/batch_1/files/photo.jpg
/imports/batch_1/files/report.pdf
```

# Updating and deleting records

A row whose `source_identifier` matches an existing record updates that record. To update or clear particular fields, or to delete records, see [Interacting with Metadata](Interacting-with-Metadata).

# For administrators

Which columns exist, their alternate names, which fields split and on what, and which column holds the source identifier are all set in the Bulkrax field mappings. See [Configuring Bulkrax](Configuring-Bulkrax), especially [Field mappings](Configuring-Bulkrax#field-mappings) and [Source Identifier](Configuring-Bulkrax#source-identifier).
