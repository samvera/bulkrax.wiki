An import can update records that already exist, clear fields, and delete records. This page explains how a CSV row changes a record. The usual way to make bulk changes is a round trip: export the records, edit the CSV, and import it again.

**On this page**

* [How a row finds the record it updates](#how-a-row-finds-the-record-it-updates)
* [What a row changes](#what-a-row-changes)
  * [Fields with several values](#fields-with-several-values)
  * [Relationships](#relationships)
  * [Files](#files)
* [Deleting records](#deleting-records)
* [Deleting and importing again](#deleting-and-importing-again)

# How a row finds the record it updates

A row updates an existing record when its `source_identifier` matches that record's. Records created by Bulkrax keep the `source_identifier` they were imported with, and an export includes it, so an exported CSV imported again updates the same records instead of creating copies.

A row can also name the record by its repository id in an `id` column, which is checked before the `source_identifier`. Exports include this column. Use it only in rows that update existing records, since an id that matches no record can make the row fail. For rows that create new records, leave the `id` column out of the CSV.

Do not change a record's `source_identifier` between imports. A row with a changed identifier and no `id` creates a new record.

# What a row changes

* **Column present, cell filled**: the field is replaced with the cell's value or values.
* **Column present, cell empty**: the field is cleared.
* **Column absent**: the field is left as it is.

The `title` column is the exception: every row needs a title, so a blank title fails the row instead of clearing it.

An administrator can change how blank cells are handled with the object factory's `transformation_removes_blank_hash_values` setting. See [Configuring Bulkrax](Configuring-Bulkrax).

## Fields with several values

A row replaces all of a field's values, so include every value you want to keep.

Starting with a record whose `description` is `first`, `second`, `third`:

| source_identifier | description_1 | description_2 | description_3 |
| --- | --- | --- | --- |
| work_1 | first | test | third |

The description becomes `first`, `test`, `third`.

| source_identifier | description_2 |
| --- | --- |
| work_1 | test |

The description becomes just `test`; `first` and `third` are removed.

## Relationships

An import adds a record to the parents its row names. It does not remove a record from a parent or collection that the row leaves out, and a blank `parents` cell removes nothing. Remove memberships in the repository itself.

## Files

A file named in a row is attached again when the row updates an existing record; it does not replace the file already there. In a round trip, leave the file columns empty or remove them unless you mean to change files. To replace the files of an importer's records, edit the importer and choose **Update and Replace Files**. See [Updating an importer](Importers-User-Interface#updating-an-importer).

To change a file set's metadata, include the file set's own row, with `model` set to `FileSet` and its `source_identifier`, as in [File sets](CSV-Importer#file-sets-files-with-their-own-metadata).

# Deleting records

To delete a record, add a `delete` column and put `TRUE` in it for each row to delete. Works, collections and file sets can all be deleted this way.

| source_identifier | title | delete |
| --- | --- | --- |
| work_1 | First Work | TRUE |
| work_2 | Second Work | |

Here `work_1` is deleted and `work_2` is updated.

The cell is read as yes or no:

* **Not deleted**: an empty cell, `0`, `f`, `F`, `false`, `FALSE`, `off` or `OFF`.
* **Deleted**: any other value, including `no`, `False` and `Off`.

To be safe, use `TRUE` for rows to delete and leave every other cell empty.

Keep the `title` column in the CSV, even when every row is being deleted. Guided Import may list `delete` as an unrecognized column; acknowledge the warning and continue.

# Deleting and importing again

A `remove_and_rerun` column is read the same way as `delete`. For each row marked in it, the record is deleted and the row is then imported again from scratch. Use it when a record is in a state an update cannot fix. Guided Import may list this column as unrecognized too.

To do the same for every record of an importer, edit the importer and choose **Remove and Rerun**. See [Updating an importer](Importers-User-Interface#updating-an-importer).
