# Index page

This page details information about existing importers. Per row there are 4 clickable options:
* **Name**: takes you to the importer show page
* **Info** (ℹ️): takes you to the importer show page
* **Edit** (✏️): takes you to the importer edit page
* **Delete** (✖️): deletes the importer

# Bulkrax Guided Importer (CSV imports only)

The Guided Import is a step-by-step wizard for setting up a CSV import in Bulkrax. It validates your spreadsheet before anything is written to the repository, surfaces problems with row-by-row detail, and lets you download a CSV of every issue it found so you can hand it back to whoever prepared the data.

The Guided Import is available in **Bulkrax 9.4 and later**.

---

## When to use it

Use the Guided Import when:

- You want to validate a CSV before committing to an import.
- You have a spreadsheet of works (and optionally a ZIP of files to attach) and want a guided setup rather than the classic importer form.
- You need to share specific row-level problems with a colleague who's preparing the data.

If you're scripting imports, automating from another system, or using a non-CSV parser (OAI, Bagit, XML), use the classic Importer flow instead.

---

## Before you start: download a CSV template

If you're preparing a new spreadsheet from scratch, click **Download CSV Template** on the Guided Import page. The template is generated from the same model and field configuration your repository uses, so the column headers will line up with what the validator expects.

Open the template in your spreadsheet tool, remove the unneeded rows and columns, fill in one row per work or collection, and save it as CSV. You can then upload it in Step 1.

---

## Step 1 — Upload & Validate

1. From the Importers area, click **Start New Import** to open the Guided Import.
2. Choose the **admin set** the new records should land in. Validation uses this selection to know which required fields and controlled vocabularies apply.
3. Provide your data. You have four options:
   - **A CSV and a ZIP as separate uploads** — upload both in one step. The CSV describes the metadata; the ZIP holds the binary files referenced in the CSV's `file` column.
   - **A single ZIP** that contains the CSV and the binaries together.
   - **A CSV alone** when your import has no attached files (metadata-only).
   - **A network path** to data already staged on the server (for example, a shared mount or a directory placed there by an administrator). Enter the path instead of uploading a file. Use this option when your data is too large to upload through the browser, or when it's already in place from another workflow.
4. Click **Validate**.

### What gets checked

The validator runs two layers of checks before anything is written to the repository:

**File-level** — applies to the whole CSV/ZIP:

- Required columns are present (e.g. `title`, `source_identifier`).
- Column headers are recognized; unrecognized headers get a "did you mean…?" suggestion.
- The CSV isn't empty or malformed.
- Files referenced in the `file:` column appear in the uploaded ZIP.

**Row-level** — applies to each row individually:

- Every row has a `source_identifier`.
- No two rows share a `source_identifier`.
- Parent and child references point to records that exist (either in this CSV or already in the repository).
- No circular parent → child relationships.
- Every required field for the row's model has a value.
- Controlled-vocabulary fields (e.g. `rights_statement`, `license`) contain valid values.

### Errors vs. warnings

- **Errors** are problems the importer can't safely guess around — missing required values, duplicate identifiers, broken references, circular relationships.
- **Warnings** are heads-ups — an existing record will be updated, the default work type will be used, files appear to be missing from the ZIP, an unrecognized column name was found.

### Overriding errors and warnings

Both errors and warnings can be overridden using the acknowledgment checkbox in the validation panel. Ticking it tells the importer "I've read this; proceed anyway" and unlocks the **Next** button.

You might want to override when:

- **The validator's view is incomplete.** For example, a parent reference fails because the parent record was loaded under a different identifier the validator doesn't know about, or a controlled-vocabulary value is correct but your local authority hasn't been updated to include it yet.
- **You're intentionally updating existing records.** The `existing_source_identifier` warning fires when a row's identifier already exists in the repository — usually that's exactly what you want, and the override lets you proceed.
- **You're loading a partial batch on purpose.** A few rows have known issues that will be cleaned up in a later pass, but you want the good rows to import now.

When in doubt, **download the validation errors CSV first** (see below), review it with whoever prepared the data, and only override when you understand what each flagged row will do at import time. Overriding does not change what the importer enforces at run time — strict checks like file paths still apply.

### About ZIP file structure

The ZIP can be laid out however you like — files at the root, in subfolders, or nested — and the importer will find them. You can zip the enclosing folder or zip just its contents; a single wrapping directory is stripped automatically.

The paths in your CSV's `file:` column should match where the file sits relative to the CSV. The validator matches by filename and warns if any referenced filename is missing from the ZIP, so you'll catch problems before the import starts, but it doesn't validate the entire path is correct.

### Downloading the validation report

If validation finds any issues, click **Download validation errors** to get a CSV containing:

- The row number of each issue
- The error or warning message
- The category of the issue
- All of the original row's columns alongside the errors

Hand this file to whoever prepared the data; they can fix the rows and send back a corrected CSV.

---

## Step 2 — Configure

Once validation passes — or its errors and warnings have been acknowledged — Step 2 collects the remaining settings:

- **Importer name** — what this import will be called in the importers list.
- **Visibility** — public, authenticated, or private.
- **Rights statement** — the default rights statement for any row that doesn't supply its own.

These are the only things you have to fill in by hand. Everything else comes from the CSV.

---

## Step 3 — Review & Start

Step 3 shows a summary of what's about to happen:

- How many works, collections, and file sets will be created or updated.
- A confirmation of the admin set chosen in Step 1 and the settings from Step 2.
- A summary of warnings and errors from the validation step.

Click **Start Import** to enqueue the import as a background job. You'll be redirected to the importers list, where you can watch the import progress.

---

## File reference

### Required columns

- `source_identifier` — a unique identifier for each row. If a row's `source_identifier` matches a record already in the repository, the importer updates that record instead of creating a new one.
- `model` — the work type for the row (e.g. `GenericWorkResource`, `ImageResource`, `CollectionResource`). Rows with no `model` use the configured default work type.
- `title` — and any other fields the work type requires.

### Relationships

- `parents` — one or more `source_identifier` values for parent records. Multiple parents can be separated by the configured delimiter (default `|`).
- `children` — one or more `source_identifier` values for child records, same delimiter rule.

Parents and children may reference records elsewhere in the same CSV *or* records that already exist in the repository.

### Files

- `file` — one or more filenames referenced from the uploaded ZIP. Multiple files can be separated by the configured delimiter (default `|`).

---

## Troubleshooting

**"Files missing from ZIP" warning, but the file is in there.**
The validator matches by filename, not by path. If two files in your ZIP have the same name, the importer can find one but not necessarily the right one. Give each file a unique name.

**The import enqueues but then fails partway through.**
Validation in Step 1 is a heads-up, not a guarantee — the importer enforces stricter path checking at run time. If a file is in the ZIP but at a different path than your CSV specifies, the validator passes but the import will fail. Match your `file:` paths to where the files actually sit relative to the CSV.

**Validation says my header is unrecognized but it's a real field.**
The validator compares headers against fields known to the configured models and their aliases. If you're using a non-default alias, confirm it's listed in your Bulkrax field mappings.

**A row was flagged as a duplicate but it's the only row with that identifier.**
A row can also be flagged with the `existing_source_identifier` *warning* if the identifier already exists in the repository. That's a notice, not a duplicate — the import will update the existing record.

**Network path import fails to find the data.**
The path must be readable by the user the Bulkrax background workers run as on the server. If the application can't list the directory, the import will fail at start. Confirm permissions with whoever administers the host.

---

## Reporting bugs

If you hit unexpected behavior, please open an issue on the Bulkrax GitHub repository using the link on the first page of the guided importer, and fill in as much of the template information as possible, such as:

- Bulkrax version and host application (Hyku, Hyrax) version.
- A redacted sample CSV that reproduces the problem, if possible.
- The validation report CSV (from **Download validation errors**) when the issue is validation-related.
- Steps to reproduce, expected behavior, and what actually happened.

---

## Quick reference: errors and warnings

### File-level

| Issue | Severity | Meaning |
|---|---|---|
| Missing required header | Error | A required column for the selected model is absent. |
| Missing `source_identifier` column | Error | The CSV has no `source_identifier` column. |
| Empty CSV | Error | The CSV has no data rows. |
| Unreadable CSV | Error | The CSV is malformed and can't be parsed. |
| Unrecognized header | Warning | A column header isn't a known field; a "did you mean…?" suggestion is included. |
| Empty column | Warning | A column has no header but contains data. |
| Missing model column | Warning | No `model` column, or every row's `model` is blank; default work type will apply. |
| Missing files | Warning | A file referenced in the CSV is not found in the ZIP. |
| No ZIP | Warning | The CSV references files but no ZIP was uploaded. |

### Row-level

| Issue | Severity | Meaning |
|---|---|---|
| Missing source identifier | Error | A row's `source_identifier` is blank. |
| Duplicate source identifier | Error | Two rows share the same `source_identifier`. |
| Invalid parent reference | Error | A parent reference doesn't match any record in the CSV or repository. |
| Invalid child reference | Error | A child reference doesn't match any record in the CSV or repository. |
| Circular reference | Error | A row participates in a parent → child cycle. |
| Missing required value | Error | A required field for the row's model is blank. |
| Invalid controlled value | Error | A controlled-vocabulary field contains a value not in the authority. |
| Existing source identifier | Warning | The `source_identifier` already exists; the import will update it. |
| Default work type used | Warning | The row has no `model`; the default work type will apply. |

# Creating a new Importer - Advanced (Legacy) Importer

## Base options

* **Name** (required): A free-text name for the Import.
* **Administrative Set** (required): A Hyrax Admin Set chosen from the provided drop-down.
* **Frequency**: Most commonly used for OAI-PMH, this field is used to specify when the import will be run. The default is 'Once (on save).
* **Limit**: If a number is provided, only that number of items are imported. This can be used to perform a small test import prior to a full import. If the value is 0 or blank, all items are imported.
* **Parser** (required): The Import Parser, eg. CSV, Bagit, XML or OAI-PMH, to use for the import, chosen from the provided drop-down. The list of parsers that appear in the drop-down is configurable, please see the [Configuration Guide](https://github.com/samvera-labs/bulkrax/wiki/Configuration) for further information. 

## Parser-specific options

Each parser has a set of fields that are drawn on the form on choosing the parser. The help text on the form should provide guidance on the use of those fields. If it doesn't, please create an [issue](https://github.com/samvera-labs/bulkrax/issues) or submit a Pull Request with improved help text.

## Saving the Importer

Three options are presented:
* **Create and Validate**: create the importer and run a 'validate_only' import - this option simulates an import but does not create any Works or Collections in Hyrax. It allows you to check for errors, to check metadata mappings and any other configured options prior to continuing to a full import run.
* **Create and Import**: create the importer and run the import.
* **Create**: create the importer but do not run the import at this time.

# Updating an existing Importer

Choose 'edit' to update an existing Importer. Fields in the importer form will be presented with the previous data and can be updated.

## Add CSV File to Import
Choose between the following options:
- Use the import path to upload the same version of the csv that was used when this importer was created or last updated
- Upload a csv from your computer

## Add Files to Import
Choose cloud files to upload. The filenames must be unique, and the filenames must be referenced in a column called 'file' in the accompanying CSV file.

## Saving the Updated Importer

Four options are presented in a modal, once you click the "Update Importer" button:
* **Update Importer**: Only update the values in the importer form. Do not update metadata or files for any works or collections.
* **Update Metadata**: Update the values in the importer form and update the metadata for all works. Do not update any files.
* **Update Metadata and Files**: Update the values in the importer form and update the metadata and files for all works. Creates new versions of the files and retains the old versions.
* **Update and Replace Files**: Update the values in the importer form and update the metadata. Completely removes all files attached to works for this importer and recreates the files from scratch.
 
Please note, options for OAI-PMH are slightly different.

# Video Demo

[Bulkrax Importer Demo](https://www.youtube.com/watch?v=I8nJpzBkm0o&t=5s)

[Bulkrax Importer Results Demo](https://www.youtube.com/watch?v=Aa9G1o0PkxU)

