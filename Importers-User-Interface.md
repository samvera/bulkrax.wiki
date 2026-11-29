An importer loads records from a file into the repository. This page covers creating an importer, running it, checking the results, and fixing rows that failed. To learn how to lay out the CSV itself, see [CSV Importer](CSV-Importer).

**On this page**

* [The importers list](#the-importers-list)
* [Guided Import (CSV only)](#guided-import-csv-only)
  * [Step 1: Upload & Validate](#step-1-upload--validate)
  * [Step 2: Configure Settings](#step-2-configure-settings)
  * [Step 3: Review & Start](#step-3-review--start)
* [Advanced Import](#advanced-import)
* [Checking an import](#checking-an-import)
  * [Statuses](#statuses)
* [Fixing failed rows](#fixing-failed-rows)
* [Updating an importer](#updating-an-importer)
* [Deleting an importer](#deleting-an-importer)
* [Troubleshooting](#troubleshooting)
* [Reporting problems](#reporting-problems)
* [Quick reference: validation problems](#quick-reference-validation-problems)
* [For administrators](#for-administrators)

# The importers list

**Importers** in the dashboard menu lists every importer you can see. Administrators see all importers; other users see the importers they created.

* **Guided Import** opens the step-by-step importer for CSV files. The button appears only when your administrator has turned Guided Import on (see [For administrators](#for-administrators)).
* **Advanced Import** opens the full importer form, which supports every parser (CSV, BagIt, XML, OAI).

Each row shows the importer's status and counts. The row's name and the info icon open the importer's page; the pencil icon edits it; the trash icon deletes it.

# Guided Import (CSV only)

Guided Import walks you through a CSV import in three steps. It checks your spreadsheet before anything is written to the repository, lists problems row by row, and lets you download those problems as a CSV to send back to whoever prepared the data.

_Available in Bulkrax 9.4 and later._

Use the [advanced form](#advanced-import) instead for BagIt, XML or OAI imports, for imports that run on a schedule, or when you need options Guided Import does not offer.

## Before you start: download a template

On the Guided Import page, click **Download a CSV template for your tenant**. The template has a column for each field your repository accepts and an explanation of each column. Fill in one row per work, collection or file set, delete the columns you do not need, and save the file as CSV.

## Step 1: Upload & Validate

1. Choose the **admin set** the new records should go into. The list shows admin sets you can deposit into. Validation uses your choice to decide which fields are required and which use controlled values.
2. Add your data in one of these ways:
   * **A CSV and a ZIP**, uploaded together. The CSV holds the metadata; the ZIP holds the files the CSV names.
   * **A single ZIP** that holds the CSV and the files.
   * **A CSV alone**, when the import attaches no files.
   * **A path on the server**: enter the full path to a CSV or ZIP file that is already on the server. It must be a file, not a folder. Ask your administrator for the path.

   You can upload at most two files: one CSV and one ZIP. The largest file you can upload is set by your repository (500 MB unless changed).
3. Click **Validate**. Validation stops after two minutes; very large files may need the advanced form.

You can tick **Skip validation** to go straight to Step 2, but you lose the record counts and the problem list.

### What gets checked

**The file as a whole:**

* Required columns are present, such as `source_identifier` and `title`.
* Every column header is a field the repository knows; an unknown header comes with a "did you mean" suggestion.
* The CSV has a header row and at least one data row.
* A ZIP holds exactly one CSV at its top level when the CSV comes from the ZIP.
* Every file the CSV names is in the ZIP.

**Each row:**

* The row has a `source_identifier`, and no other row has the same one.
* Each parent and child it names exists, in this CSV or already in the repository.
* No row is its own ancestor through a chain of parents.
* Every field required for the row's work type has a value.
* Controlled fields, such as `rights_statement` and `license`, hold values from their list. See [Controlled Fields](Controlled-Fields).

### Errors and warnings

* **Errors** are problems the import cannot work around: a missing required value, a repeated `source_identifier`, a parent or child that does not exist, a circular relationship, or a file missing from the ZIP.
* **Warnings** are things to confirm: a row will update a record that already exists, a row has no work type so the default will be used, a column header is not recognized, or a column has data but no header.

To continue past errors or warnings, tick the acknowledgment box. This tells the importer you have read the list and want to go ahead. Rows with problems are still checked during the import itself, so a row with a real error fails then.

Reasons to go ahead anyway:

* **You are updating records on purpose.** The "existing record" warning means a row matches a record already in the repository, and the import will update it.
* **The check cannot see everything.** For example, a value is correct but your local list of allowed values has not been updated yet.
* **You are importing part of a batch.** A few rows have known problems you will fix later.

If in doubt, download the problem list first and review it with whoever prepared the data.

### Download the problem list

When validation finds problems, click **Download errors CSV**. The file has every row of your CSV, with each row's errors and warnings next to it. Send it to whoever prepared the data; they can fix the rows and send back a corrected CSV. The download is available for one hour after validation.

### How files in a ZIP are found

Put the files at the top level of the ZIP, beside the CSV, or directly inside a `files` folder, and give only the file name in the CSV (`photo.jpg`, not `images/photo.jpg`). The whole set may sit inside one folder. Validation matches files by **file name only**, so it will not catch a file the import cannot find because it is in another folder. See [CSV Importer: Files in a ZIP](CSV-Importer#files-in-a-zip).

## Step 2: Configure Settings

* **Importer name**: filled in as "CSV Import - " and today's date; change it to something you will recognize later.
* **Visibility**: the access for rows that do not set their own visibility. Defaults to Public.
* **Optional Settings**:
  * **Default Rights Statement**: used for rows with no rights statement. If the work type requires a rights statement and your CSV has no `rights_statement` column, you must choose one.
  * **Override Rights Statement**: use the default rights statement for every row, even rows that have their own.
  * **Test Limited Records**: import only the first N rows, to try a small batch first.

## Step 3: Review & Start

Step 3 summarizes the import: how many works, collections and file sets will be created or updated, the admin set and settings you chose, and the problems found. Click **Start Import**. The import runs in the background; you can follow it from the importers list.

# Advanced Import

The advanced form supports every parser and every importer option.

## Fields

* **Name** (required): a name for the importer. It does not affect the imported records.
* **Administrative Set** (required in Hyrax and Hyku): the admin set new records go into.
* **Frequency**: how often the importer runs. Use **Once (on save)** for a CSV. Other values are for OAI harvests that repeat.
* **Limit**: import only this many records, to test a small batch. Leave blank or 0 to import everything.
* **Parser** (required): the kind of data: CSV, BagIt, XML or OAI. Your administrator chooses which parsers appear. Choosing a parser adds that parser's fields to the form, such as visibility (**Default Visibility** for CSV), rights statement, and where the data comes from.

The advanced form does not check your data before the import starts. A row missing a field its work type requires fails during the import, with an error such as "failed_validation - Creator can't be blank". Guided Import finds these problems before anything is imported.

For CSV imports, **Generate CSV Import Template** downloads the same template Guided Import offers.

## Saving

* **Create and Import**: save the importer and start the import.
* **Create**: save the importer without running it. Its status is Pending until you run it.
* **Create and Validate**: save the importer and run a trial that checks the data without creating records. This button appears only when your administrator has turned it on. When the trial finishes, the importer's page shows **Continue** to run the real import or **Discard** to delete the importer.

# Checking an import

Open an importer from the list to see its page: its settings, its **Parser fields** and **Field mapping** (click to expand), and its counts of works, collections and file sets. Below that, a table lists every entry, with its type.

An **entry** is one row of your data. Each entry has:

* **Identifier**: the row's `source_identifier`. Click it to see the entry's raw metadata (as it was in your file), its parsed metadata (as it was sent to the repository), any error, and a link to the record.
* **Entry ID**: a number Bulkrax gives the entry. It is unique to this importer.
* **Status** and any **Errors**.

The importer's page also has **Download Original File** (or **Download Original Files**) to get back the data you uploaded.

## Statuses

| Status | Meaning |
|---|---|
| Pending | Waiting to run, or still running. |
| Complete | Finished without errors. |
| Complete (with failures) | Finished, but some entries failed. |
| Failed | The importer, or this entry, could not be completed. Open it to read the error. |
| Skipped | The entry came from an earlier run and was not part of this run, for example because its row is not in the new file. |
| Deleted | The entry's record was deleted by a `delete` row. |

After a **Create and Validate** trial, the importer's page shows **Continue** and **Discard** instead of a final status.

# Fixing failed rows

When some entries fail, there are several ways to fix and rerun them.

## Correct only the failed rows

1. On the importer's page, click **Export Errored Entries**. This downloads a CSV of the rows that failed.
2. Fix those rows.
3. Click **Upload Corrected Entries** (CSV importers only), add the corrected CSV, and click **Import Corrected Works**. Upload only the CSV; the files from the original import are still used. Only the rows in that file are imported again; the importer's other entries show as Skipped for that run.

Both buttons appear only when the importer has failed entries.

## Rerun entries from the edit form

Edit the importer and, under **Add CSV or ZIP File to Import**, choose **Existing Entries**. Tick the statuses to rerun, such as Failed, then choose an update option (below). Use this when the data was right and the failure came from something you have since fixed, such as a missing collection.

## Rerun one entry

In the entries table, the circular arrow on a row offers:

* **Build**: import this entry again.
* **Remove and then Build**: delete the entry's record, then import it again.

The trash icon deletes the entry **and the record it created**. You are asked to confirm.

# Updating an importer

Click the pencil icon to edit an importer. The form shows its current settings, which you can change. For a CSV importer you can upload a new file, give a new path on the server, or rerun existing entries.

Click **Update Importer** to choose what happens. For an importer that has never run, the choices are **Update Importer** (save the form only) and **Update and Import**. For an importer that has run:

* **Update Importer**: save the form only. Records are not changed.
* **Update Metadata**: save the form and update the metadata of every record. Files are not changed.
* **Update Metadata and Files**: save the form and update the metadata and files of every record.
* **Update and Replace Files**: save the form, update the metadata, remove every file attached to this importer's works, and attach the files again from scratch.
* **Remove and Rerun**: delete every record this importer created, then import them all again. You are asked to confirm.

OAI importers offer **Update and Harvest Updated Items** and **Update and Re-Harvest All Items** instead.

To update or delete individual records through a new CSV, see [Interacting with Metadata](Interacting-with-Metadata).

# Deleting an importer

Click the trash icon on the importer's row and confirm. This deletes the importer and its entries. **The records it imported stay in the repository.** To delete records, use a `delete` column (see [Interacting with Metadata](Interacting-with-Metadata#deleting-records)) or delete the entries one by one before deleting the importer.

# Troubleshooting

**Validation passes, but the import fails to find a file.**
Validation matches files by name only; the import looks for each file beside the CSV or in the `files` folder. Move any files out of other folders, and check capitalization: `Photo.JPG` and `photo.jpg` are different files.

**Two files in the ZIP have the same name in different folders.**
Validation cannot tell them apart. Give every file a unique name.

**A column I know is a real field is reported as unrecognized.**
Validation compares headers to the fields your repository's work types define and the alternate names in your field mappings. Check the spelling against the template, or ask your administrator whether the column has another name.

**A row is flagged as matching an existing record, but it is the only row with that identifier.**
That warning means the identifier already exists in the repository, not in your CSV. The import will update that record.

**The import cannot find data at a path on the server.**
The path must point to a CSV or ZIP file that the server's background workers can read. Ask your administrator to check the path and its permissions.

# Reporting problems

Guided Import's first page links to the Bulkrax issue tracker. Include:

* Your Bulkrax version and your Hyku or Hyrax version.
* A small sample CSV that shows the problem, with private data removed.
* The problem list (**Download errors CSV**) if the problem is with validation.
* What you did, what you expected, and what happened.

# Quick reference: validation problems

## Whole file

| Problem | Severity | Meaning |
|---|---|---|
| Missing required column | Error | A column required for the work type is missing. When the only missing column is `rights_statement`, this is a warning and you choose a default rights statement in Step 2. |
| Missing `source_identifier` column | Error | The CSV has no `source_identifier` column. |
| Empty CSV | Error | The CSV has no header row or no data rows. |
| No CSV, or more than one, in the ZIP | Error | A ZIP uploaded on its own must hold exactly one CSV at its top level. |
| Files missing from the ZIP | Error | A file the CSV names is not in the ZIP. |
| Unrecognized column | Warning | A header is not a known field; a suggestion is included. |
| Column with no header | Warning | A column has data but no header. |
| No work type column | Warning | There is no `model` column, or it is blank in every row; the default work type is used. |
| No ZIP | Warning | The CSV names files but no ZIP was uploaded. |

## Each row

| Problem | Severity | Meaning |
|---|---|---|
| Missing source identifier | Error | The row's `source_identifier` is blank. |
| Duplicate source identifier | Error | Another row has the same `source_identifier`. |
| Unknown parent | Error | A parent does not match any row in the CSV or record in the repository. |
| Unknown child | Error | A child does not match any row in the CSV or record in the repository. |
| Circular relationship | Error | The row is its own ancestor through its parents. |
| Missing required value | Error | A field required for the row's work type is blank. |
| Value not allowed | Error | A controlled field holds a value that is not in its list. |
| Existing record | Warning | The row's `source_identifier` matches a record in the repository, which will be updated. |
| Default work type | Warning | The row has no `model`, so the default work type is used. |

# For administrators

* Guided Import is off by default; without it, users see only Advanced Import. In Hyku it is turned on per tenant: in the tenant's dashboard, open the **Features** page (Dashboard > Configuration > Features) and enable **Include guided import**. In other applications, set the environment variable `BULKRAX_GUIDED_IMPORTER` to `true`, or `config.guided_import_enabled = true` in the Bulkrax initializer.
* **Create and Validate** appears on the advanced form when the environment variable `SHOW_CREATE_AND_VALIDATE` is `true`.
* Which parsers appear in the Parser list is set in the Bulkrax configuration. See [Configuring Bulkrax](Configuring-Bulkrax).
