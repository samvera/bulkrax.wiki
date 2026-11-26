Bulkrax adds and changes many records at once in a Hyrax or Hyku repository, and exports records so you can edit them or move them elsewhere. This page explains the main ideas and points you to the page for each task.

**On this page**

* [What Bulkrax does](#what-bulkrax-does)
* [Where to find it](#where-to-find-it)
* [Words used in these pages](#words-used-in-these-pages)
* [A typical import](#a-typical-import)
* [A typical round trip](#a-typical-round-trip)
* [Where to go next](#where-to-go-next)

# What Bulkrax does

* **Import** creates works, collections and file sets from a file, or updates or deletes records that already exist.
* **Export** writes records out as a CSV (or as BagIt bags), with their files if you want them.
* **Round trip** combines the two: export records, edit the CSV, and import it again to change many records at once.

Bulkrax reads CSV files, BagIt bags, XML files and OAI-PMH feeds. Your repository may offer only some of these. Most collection managers use CSV.

# Where to find it

In the repository dashboard menu, choose **Importers** or **Exporters**. Administrators see every importer and exporter; other users see the ones they created. If you do not see these menu items, ask your repository administrator for access.

# Words used in these pages

| Word | Meaning |
|---|---|
| Importer | A saved import: its settings, its data file, and the results of every time it ran. An importer can be run again. |
| Exporter | A saved export: its settings and the files it produced. |
| Entry | One row of an import or export, and the record it created or updated. Each entry has its own status and error. |
| `source_identifier` | The identifier in your data that Bulkrax uses to recognize a record on later imports. Each row needs a unique one. |
| Work type (`model`) | What a row creates, such as a particular kind of work, a `Collection` or a `FileSet`. |
| File set | A file attached to a work, with its own metadata such as a title. |
| Admin set | The administrative set new works are deposited into. You choose it when you create an importer. |

# A typical import

1. Download the CSV template from the importer page and fill in one row per record. See [CSV Importer](CSV-Importer).
2. Put the CSV and its files in a ZIP. See [Files in a ZIP](CSV-Importer#files-in-a-zip).
3. Upload them with Guided Import, fix anything validation reports, and start the import. See [Importers User Interface](Importers-User-Interface).
4. Open the importer to check each entry's status, and fix any rows that failed. See [Fixing failed rows](Importers-User-Interface#fixing-failed-rows).

# A typical round trip

1. Export the records you want to change, as CSV. See [Exporters User Interface](Exporters-User-Interface).
2. Edit the CSV. Keep the `source_identifier` and `id` columns as they are.
3. Import the edited CSV. Each row updates the record it came from. See [Interacting with Metadata](Interacting-with-Metadata).

# Where to go next

* [Importers User Interface](Importers-User-Interface): create, validate, run and fix imports.
* [CSV Importer](CSV-Importer): how to lay out a CSV.
* [Interacting with Metadata](Interacting-with-Metadata): updating, clearing and deleting records.
* [Visibility, Embargoes, and Leases](Visibility,-Embargoes,-and-Leases): access settings.
* [Exporters User Interface](Exporters-User-Interface): create and download exports.
* [Troubleshooting](Troubleshooting): common errors.
