Bulkrax behaviors that regularly surprise administrators and collection managers, each with what to do about it. Most are explained in more detail on the page linked from each item.

**On this page**

* [Configuration](#configuration)
* [CSV data](#csv-data)
* [Files](#files)
* [Updating and deleting](#updating-and-deleting)
* [Jobs and timing](#jobs-and-timing)
* [Exports](#exports)

# Configuration

* **Importers keep their own copy of the field mappings.** Changing the mappings does not change existing importers until each is saved again through its edit form. [Configuring Bulkrax](Configuring-Bulkrax#where-configuration-lives)
* **Field mappings must match the work types' fields.** With flexible metadata, a profile change without a matching mapping change makes columns silently skip on import and fields disappear from exports. [Troubleshooting](Troubleshooting#fields-missing-from-imports-or-exports)
* **`split: true` splits on colons too.** The default pattern is `/\s*[:;|]\s*/`, which breaks URLs and "Title: subtitle". Give each mapping an explicit pattern such as `/\s*[|]\s*/`. [Configuring Bulkrax](Configuring-Bulkrax#splitting-a-cell-into-several-values)
* **The global split and join settings do nothing in Bulkrax 10.0.** `multi_value_element_split_on` and `multi_value_element_join_on` are ignored; set `split:` and `join:` on each mapping. [Configuring Bulkrax](Configuring-Bulkrax#splitting-a-cell-into-several-values)
* **Only the first `from` name of the source identifier mapping is read.** Other names in its list are ignored. [Configuring Bulkrax](Configuring-Bulkrax#source-identifier)
* **The default work identifier is the `source` field.** Without a mapping marked `source_identifier: true`, identifiers are stored in the descriptive Source field. Use a dedicated field, as Hyku does with `bulkrax_identifier`. [Configuring Bulkrax](Configuring-Bulkrax#work-identifier)
* **With flexible metadata, the work identifier field must be in the profile** for every work type, file set and collection, or re-imports create duplicates. [Repository modes](Repository-Modes#flexible-metadata-in-more-detail)
* **Valkyrie applications must set the object factory.** The generated initializer sets the ActiveFedora factory. [Installing and enabling Bulkrax](Installing-and-Enabling-Bulkrax#valkyrie-repositories)
* **Nobody can import until permissions are granted** (Bulkrax 10.0 and later). [Installing and enabling Bulkrax](Installing-and-Enabling-Bulkrax#permissions)
* **In Hyku, Guided Import is a per-tenant feature**, not the `BULKRAX_GUIDED_IMPORTER` variable. [Installing and enabling Bulkrax](Installing-and-Enabling-Bulkrax#hyku)

# CSV data

* **Headers are case-sensitive.** `Title` is not `title`.
* **A number after an underscore anywhere in a header is dropped.** `creator_1` maps to `creator`, but so does `date_2020` to `date`.
* **Cells are not split unless the mapping says so.** `a; b` is one value. Use numbered columns, or ask for a `split:` on the mapping. [CSV Importer](CSV-Importer#several-values-in-one-field)
* **A `model` value that names no work type silently uses the default work type.** Check the spelling against the template.
* **A column mapped to a field the work type does not have is skipped without an error.** Guided Import lists it as unrecognized.
* **A collection created in the repository's own forms has no source identifier.** Refer to it by its id in `parents`. [CSV Importer](CSV-Importer#collections-and-relationships)
* **An import never removes a record from a collection or parent**, and a blank `parents` cell removes nothing. [Interacting with Metadata](Interacting-with-Metadata#relationships)
* **A parent or child identifier that matches nothing is not reported** in Bulkrax 10.0; the row still shows Complete. Use Guided Import. [Troubleshooting](Troubleshooting#relationships-are-missing)

# Files

* **Files must be beside the CSV or in its `files` folder**, named without a folder path. Validation matches by name only, so a file inside another folder passes validation and fails the import. [CSV Importer](CSV-Importer#files-in-a-zip)
* **File names must not contain colons**, because the `file` column splits on `:` as well as `|` and `;`.
* **Spaces in file names become underscores** when a ZIP is unpacked. Leave spaces out.
* **Importing a row again attaches its files again.** A round trip with file columns, or re-importing a BagIt bag, adds copies. Leave file columns out unless files should change, or use **Update and Replace Files**. [Interacting with Metadata](Interacting-with-Metadata#files)
* **In a BagIt bag, every work gets every file in the bag.** Put one work in each bag. [BagIt Importer](BagIt-Importer#laying-out-bags)
* **XML imports do not complete in Bulkrax 10.0** (#1322, #1323). [XML Importer](XML-Importer#xml-imports-in-bulkrax-100)

# Updating and deleting

* **Any value in the `delete` column deletes, except a short list.** `false`, `FALSE`, `f`, `F`, `0`, `off` and `OFF` do not delete; `no` and `False` do. Use `TRUE` or leave the cell empty. [Interacting with Metadata](Interacting-with-Metadata#deleting-records)
* **An empty cell clears the field; a missing column leaves it alone.** Remove columns you do not mean to change. [Interacting with Metadata](Interacting-with-Metadata#what-a-row-changes)
* **Deleting an importer keeps its records.** Deleting an *entry* deletes its record. [Importers User Interface](Importers-User-Interface#deleting-an-importer)
* **On an exporter's page, deleting an entry deletes the repository record it exported.** [Exporters User Interface](Exporters-User-Interface#deleting-an-exporter)

# Jobs and timing

* **Relationships appear a few minutes after the records.** They are linked by a separate job after the import's rows run. [Troubleshooting](Troubleshooting#relationships-are-missing)
* **A relationship to a record that does not exist is retried quietly** every 10 minutes, five times, without an error anywhere. [Troubleshooting](Troubleshooting#relationships-are-missing)
* **Workers must listen to the ingest queue, `import`, `export` and `default`.** Importers stuck on Pending usually mean a queue has no worker. [Installing and enabling Bulkrax](Installing-and-Enabling-Bulkrax#background-jobs-and-queues)
* **Lock errors are not retried in Bulkrax 10.0.** Run the failed entries again. [Troubleshooting](Troubleshooting#rows-fail-with-a-lock-error)

# Exports

* **Only mapped fields are exported.** [Configuring Bulkrax](Configuring-Bulkrax#field-mappings)
* **Exporting from an importer includes only the rows that importer created**, so file sets get rows only if the importer imported them as file set rows. [Exporters User Interface](Exporters-User-Interface#what-to-export)
* **Exported file names can change extension** (`.txt` can become `.text`); the CSV's file columns match the exported names. [CSV Exporter](CSV-Exporter#files)
* **The `model` column uses the repository's names**, such as `GenericWorkResource`. [CSV Exporter](CSV-Exporter#the-csv)
* **Only the latest run's ZIPs can be downloaded.** [Exporters User Interface](Exporters-User-Interface#downloading-an-export)
