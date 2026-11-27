This page lists common import errors, what they mean, and how to fix them. The first part is for anyone running imports; the second part is for administrators with access to the server.

To find an error, open the importer. If the importer itself shows **Failed**, expand **Errors** at the top of its page. Otherwise look at the entries with status **Failed**, and click an entry's identifier to see its error, under **Errors**. Validation messages from Guided Import are explained in [Importers User Interface](Importers-User-Interface#quick-reference-validation-problems).

**On this page**

* [Check your CSV before importing](#check-your-csv-before-importing)
  * [When validation and the import disagree](#when-validation-and-the-import-disagree)
* [For everyone](#for-everyone)
  * [The import fails before any rows run](#the-import-fails-before-any-rows-run)
  * [A row fails](#a-row-fails)
  * [Relationships are missing](#relationships-are-missing)
* [For administrators](#for-administrators)
  * [Stopping an import or export](#stopping-an-import-or-export)
  * [Fields missing from imports or exports](#fields-missing-from-imports-or-exports)
  * [Rows fail with a lock error](#rows-fail-with-a-lock-error)
  * [Errors from ActiveFedora repositories](#errors-from-activefedora-repositories)
  * [Checking an importer from the Rails console](#checking-an-importer-from-the-rails-console)

# Check your CSV before importing

Most of the errors on this page can be caught before anything is written to the repository. For CSV imports, use [Guided Import](Importers-User-Interface#guided-import-csv-only): it checks required columns and values, identifiers, parents and children, controlled values, and the files in your ZIP, and lists every problem by row. Fix what it reports, then start the import. The advanced form runs no such check, so its problems only appear as failed entries after the import.

Guided Import appears on the importers page only when your administrator has turned it on.

## When validation and the import disagree

Guided Import is meant to report exactly what the import will do. If a row passes validation but fails during the import, or validation reports a problem that the import does not have, please [report it as a bug](https://github.com/samvera/bulkrax/issues/new?template=guided_import_bug_report.md), using the same Guided Import bug report form linked from the Guided Import page. Include the validation report (**Download errors CSV**), the entry's error from the importer, and a small sample CSV with private data removed.

These differences are known in Bulkrax 10.0 and do not need to be reported:

* **Files in folders.** Validation matches files by name only. The import looks for each file beside the CSV or in its `files` folder, so a file inside another folder passes validation but fails the import.
* **Controlled values.** Validation checks a controlled column only when its header is the field's own name, such as `rights_statement`, and checks the whole cell as one value. A cell holding several values, or a column using another name for the field, can be reported differently from how the import treats it.
* **Visibility, embargoes and leases.** Validation does not check these values. The repository checks them when the import saves the record, so an invalid value or a past date fails the row then.
* **`delete` and `remove_and_rerun` columns.** Validation lists them as unrecognized columns. The import uses them as described in [Interacting with Metadata](Interacting-with-Metadata#deleting-records).
* **Several identifiers in one `children` cell.** Validation splits the cell on `|`, `;` or `:`, but the import reads it as one identifier unless your administrator has set the column to split. Use numbered columns (`children_1`, `children_2`) instead.
* **Relationships.** Validation confirms that each parent and child exists. The import links them a few minutes after the records are created, so they do not appear right away.
* **Repositories using ActiveFedora.** Validation cannot read which fields a work type requires, so missing required values are found only during the import.

# For everyone

## The import fails before any rows run

**"File .../files/photo.jpg does not exist"**
A file named in the CSV is not where Bulkrax looks for it. Check that the name in the CSV matches the file exactly, including capitalization and extension, and that the file is beside the CSV or in its `files` folder. See [Files in a ZIP](CSV-Importer#files-in-a-zip).

**"Missing at least one required element, missing element(s) are: title"**
The CSV has no column for a required field. Add the column (usually `title` or `source_identifier`).

## A row fails

**The importer shows "Failed with Invalid Records"**
One or more rows have no `source_identifier`, so they were skipped; the other rows still imported. On the importer's page, expand **Errors**: the error trace lists each skipped row as "Missing source_identifier for ...". Fill in the identifier for those rows and import them again.

**"Missing required elements, missing element(s) are: title"**
The row's required cell is empty. Fill it in. Rows that update existing records need a title too.

**"failed_validation - Creator can't be blank"** (or another field)
The row's work type requires that field, and the row leaves it empty. Which fields are required depends on the work type and, in repositories with flexible metadata, on the admin set; collections can have required fields too. Fill in the field, or choose a **Default Rights Statement** on the importer form if the missing field is the rights statement. Guided Import reports these before the import starts.

**"File not found: ... Check the file column in your CSV ..."**
The file named in this row is not in the import. Check the name, or add the file to the ZIP, and run the row again.

**"File set must have a filename"** or **"File set must be related to at least one work"**
A file set row needs a file in its `file` column and its work in `parents`. See [File sets](CSV-Importer#file-sets-files-with-their-own-metadata).

**"... is not a valid and/or active authority ID for the ... field"**
A rights statement, license or other controlled value is not in the repository's list. See [Controlled Fields](Controlled-Fields).

**"Values must be valid URIs"** for location (`based_near`)
Use a URI, such as a GeoNames URI, instead of a place name. See [Controlled Fields](Controlled-Fields#location-based_near).

**"... must use a future date"**
An embargo release date or lease expiration date is in the past. See [Visibility, Embargoes, and Leases](Visibility,-Embargoes,-and-Leases).

After fixing rows, run them again: see [Fixing failed rows](Importers-User-Interface#fixing-failed-rows).

## Relationships are missing

Parents and children are linked a few minutes after the records are created, once every row of the import has finished. Until then, records appear without their collections or parent works; wait and refresh.

If a relationship is never made:

* **The parent or child exists but failed to link**: the **parent's** entry shows why, for example "Parent record ... not yet available" or "could not find child record". Check that the record imported successfully, then run the parent's entry again.
* **The identifier matches no record at all**: in Bulkrax 10.0 nothing reports it. The row that names the missing parent or child still shows Complete; it just never appears in that collection or work. Check the identifiers in `parents` and `children` against existing records, or use Guided Import, which reports unknown parents and children before the import.

# For administrators

## Stopping an import or export

Stop the background workers before clearing jobs. Sidekiq and Delayed Job hold the jobs they are running and queue them again if they fail. Once the workers are stopped, remove the jobs from the queues and from the retry set, then start the workers again.

## Fields missing from imports or exports

The Bulkrax field mappings decide which CSV columns go to which fields. They must match the fields your work types actually have. Bulkrax does not read the mappings from the work types, so the two are kept in step by hand.

* **Where the fields are defined**: in the work type's model, or, in repositories with flexible metadata, in the metadata profile (M3).
* **Where the mappings are set**: in Hyku, a per-tenant setting (`bulkrax_field_mappings`) whose defaults match Hyku's default metadata profile. In other applications, the Bulkrax initializer (`config/initializers/bulkrax.rb`).

When a field and the mappings do not match:

* **Importing a field with no mapping**: a column whose header is exactly the field's name still imports, with one value per cell. Other column names for it, splitting a cell into several values, and other options need a mapping.
* **Importing a field the work type does not have**: a column mapped to a field that is not on the work type (or not in the admin set's metadata profile) is skipped, without an error on the row. Guided Import lists the column as unrecognized.
* **Exporting a field with no mapping**: the field is left out of the export. Its values stay in the repository; a round trip simply does not change them.
* **Existing importers** keep the mappings they were created with. Re-save an importer through its edit form to give it the current mappings.

Whenever a work type or metadata profile gains, loses or renames a field, update the field mappings to match, then test with Guided Import and a small export.

## Rows fail with a lock error

`Hyrax::LockManager::UnableToAcquireLockError` means several rows tried to save to the same record at once, typically many file sets added to one work. In Bulkrax 10.0 the row fails and is not retried automatically. Run the failed entries again once the import finishes. To make this less likely, order the CSV so that rows for the same work are not next to each other.

## Errors from ActiveFedora repositories

These apply only to repositories still using ActiveFedora (Bulkrax 10 and earlier):

* **`ActiveFedora::ObjectNotFoundError - Couldn't find Collection with 'id'=...`**: the collection named in the row does not exist. Create it or correct the identifier.
* **`Ldp::Gone` or other LDP errors**: Bulkrax could not reach Fedora, or two processes saved the same object at once. Check the Fedora connection, then run the entries again.

## Checking an importer from the Rails console

```ruby
importer = Bulkrax::Importer.find(IMPORTER_ID)

importer.valid_import?   # false means the file failed the checks that run before any rows
importer.last_error      # the importer's own error, if any

parser = importer.parser
parser.records           # the rows Bulkrax read; empty means the file or metadata path is wrong

importer.import_objects  # run the import again in this console

entry = importer.entries.first
entry.last_error         # nil when the entry ran without error
entry.build_metadata
entry.parsed_metadata    # the attributes sent to the repository
entry.build              # import this entry again; the error, if any, is saved on the entry
entry.last_error
entry.factory.find       # the record this entry created or updated
```
