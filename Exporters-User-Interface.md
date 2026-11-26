An exporter writes records out of the repository as a CSV or as BagIt bags, with their files if you choose. This page covers creating an exporter, choosing what it exports, downloading the result, and updating or deleting it. What the exported files contain is described in [CSV Exporter](CSV-Exporter) and [BagIt Exporter](Bagit-Exporter).

**On this page**

* [The exporters list](#the-exporters-list)
* [Creating an exporter](#creating-an-exporter)
  * [What to export](#what-to-export)
  * [Filters](#filters)
  * [Format and options](#format-and-options)
* [Downloading an export](#downloading-an-export)
* [Statuses](#statuses)
* [Updating an exporter](#updating-an-exporter)
* [Deleting an exporter](#deleting-an-exporter)

# The exporters list

**Exporters** in the dashboard menu lists every exporter you can see. Administrators see all exporters; other users see the exporters they created.

Each row shows the exporter's **Name**, **Status**, **Date Exported** and **Downloadable Files**. The info icon opens the exporter's page, the pencil edits it, and the × deletes it. Click **New** to create an exporter.

# Creating an exporter

## What to export

* **Name** (required): a name to recognize the exporter by.
* **Type of Export** (required):
  * **Metadata Only**: a CSV of the records' metadata.
  * **Metadata and Files**: the CSV plus each record's files.
* **Export From** (required), then choose the source in the drop-down that appears:
  * **Importer**: the records an importer created, as rows. Only entries whose status is Complete are exported. File sets get rows only if the importer created them as file set rows; the files of the exported works are still included in a **Metadata and Files** export.
  * **Collection**: the collection, the works directly in it, the collections directly in it, and the works' file sets. Works inside those child collections are not included. Start typing the collection's title; suggestions appear after two characters.
  * **Work Type**: every work of one type, with its file sets.
  * **All**: every work and collection in the repository, with the works' file sets.

  You export only records you have permission to see.

## Filters

All filters are optional.

* **Limit**: export at most this many records. Leave blank or 0 to export everything.
* **Filter By Date**: export only records last modified between **Start Date** and **End Date**. Leave End Date blank to mean today.
* **Visibility**: export only records with this visibility, or **Any**.
* **Status**: export only works in this review (workflow) state, such as deposited. Useful in repositories that use mediated deposit.

## Format and options

* **Export Format** (required): **CSV - Comma Separated Values** or **Bagit**. Nothing is selected until you choose one.
* **Include Generated Metadata?**: also export fields the system sets, such as dates of creation and modification. These columns cannot be imported again.
* **Include Thumbnails?**: also export each work's thumbnail. These columns cannot be imported again.

Click **Create and Export** to save the exporter and start the export, or **Create** to save it without running it.

# Downloading an export

When the export finishes, choose a file under **Downloadable Files** and click **Download**, on the exporters list or the exporter's page. Every export is a ZIP file. A large export is split into several ZIPs of up to 1,000 records each; download each one.

Each time an exporter runs, it makes new ZIPs, and only the latest run's ZIPs are offered for download.

# Statuses

| Status | Meaning |
|---|---|
| Pending | Waiting to run, or still running. |
| Complete | Finished. |
| Complete (with failures) | Finished, but some records could not be exported. |
| Failed | The export stopped. Open the exporter to read the error. |

The exporter's page lists each exported record as an entry, with its status and any error.

# Updating an exporter

Click the pencil icon to change an exporter's settings. Then click:

* **Update Exporter**: save the settings without exporting.
* **Update and Re-Export All Items**: save the settings and run the export again.

# Deleting an exporter

Click the × on the exporter's row and confirm. This deletes the exporter and its entries. It does not delete any records from the repository.

On an exporter's page, the trash icon next to an entry is different: it deletes **the repository record** that entry exported, not just the entry. You are asked to confirm.
