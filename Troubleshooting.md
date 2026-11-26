This page lists common import errors, what they mean, and how to fix them. The first part is for anyone running imports; the second part is for administrators with access to the server.

To find an error, open the importer and look at the entries with status **Failed**. Click an entry's identifier to see its error, under **Errors**. Validation messages from Guided Import are explained in [Importers User Interface](Importers-User-Interface#quick-reference-validation-problems).

**On this page**

* [For everyone](#for-everyone)
  * [The import fails before any rows run](#the-import-fails-before-any-rows-run)
  * [A row fails](#a-row-fails)
  * [Relationships are missing](#relationships-are-missing)
* [For administrators](#for-administrators)
  * [Stopping an import or export](#stopping-an-import-or-export)
  * [Rows fail with a lock error](#rows-fail-with-a-lock-error)
  * [Errors from ActiveFedora repositories](#errors-from-activefedora-repositories)
  * [Checking an importer from the Rails console](#checking-an-importer-from-the-rails-console)

# For everyone

## The import fails before any rows run

**"File .../files/photo.jpg does not exist"**
A file named in the CSV is not where Bulkrax looks for it. Check that the name in the CSV matches the file exactly, including capitalization and extension, and that the file is beside the CSV or in its `files` folder. See [Files in a ZIP](CSV-Importer#files-in-a-zip).

**"Missing at least one required element, missing element(s) are: title"**
The CSV has no column for a required field. Add the column (usually `title` or `source_identifier`).

**"Failed with Invalid Records" and "Missing source_identifier for ..."**
One or more rows have no `source_identifier`. Fill it in for every row.

## A row fails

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

If a relationship is never made, the **parent's** entry shows why, for example "Parent record ... not yet available" or "could not find child record". Check that the parent or child identifier in the CSV is correct and that that record imported successfully, then run the parent's entry again.

# For administrators

## Stopping an import or export

Stop the background workers before clearing jobs. Sidekiq and Delayed Job hold the jobs they are running and queue them again if they fail. Once the workers are stopped, remove the jobs from the queues and from the retry set, then start the workers again.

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
