Bulkrax imports and exports records in bulk for Hyrax and Hyku repositories, and for Rails applications without Hyrax.

## Using Bulkrax

For collection managers who import and export records.

* [Getting Started](Getting-Started): what Bulkrax does, the words these pages use, and where to start.

**Importing**
* [Importers User Interface](Importers-User-Interface): create, validate, run, and fix imports, including Guided Import.
* [CSV Importer](CSV-Importer): how to lay out a CSV, its columns, relationships, and files.
  * [Visibility, Embargoes, and Leases](Visibility,-Embargoes,-and-Leases): setting access on imported records.
  * [Controlled Fields](Controlled-Fields): fields whose values must come from a list, such as rights statements.
* Other formats: [BagIt Importer](BagIt-Importer), [XML Importer](XML-Importer), [OAI Importer](OAI-Importer).

**Changing records you have already imported**
* [Interacting with Metadata](Interacting-with-Metadata): updating, clearing, and deleting records through an import.

**Exporting**
* [Exporters User Interface](Exporters-User-Interface): create and download exports.
* [CSV Exporter](CSV-Exporter): what an exported CSV contains, and round tripping.
* [BagIt Exporter](Bagit-Exporter): exporting records as BagIt bags.

## Configuring Bulkrax

For administrators who install Bulkrax and set it up for their users.

* [Installing and enabling Bulkrax](Installing-and-Enabling-Bulkrax): installing, permissions, background job queues, optional features, and Hyku.
* [Configuring Bulkrax](Configuring-Bulkrax): parsers, field mappings, identifiers, and every other setting.
* [Repository modes](Repository-Modes): how ActiveFedora, Valkyrie, flexible metadata and applications without Hyrax differ.
* [Common gotchas](Common-Gotchas): behaviors that regularly surprise administrators and collection managers.
* [Using Bulkrax without Hyrax](Using-Bulkrax-without-Hyrax): running Bulkrax in a Rails application without Hyrax.

## Developing with Bulkrax

For developers who extend Bulkrax.

* [Customizing Bulkrax](Customizing-Bulkrax): custom parsers, entries, and local processing.
* [Importer Job Overview](https://github.com/samvera/bulkrax/wiki/Bulkrax::ImporterJob-Overview) and [Importer process flowchart](Importer-process-flowchart): how an import runs.
* [JSON API](JSON-API) and [Command Line Interface](CLI): creating and running importers without the web interface.
* [Status Info entity relationship diagram](ERD-Status-Info): how statuses are stored.

## Upgrading and older versions

* [Release notes](https://github.com/samvera/bulkrax/releases): what changed in every version, and what to do when upgrading to it. Start here for version 6.0 and later.
* Upgrade guides for earlier versions: [5.0](Upgrading-to-Version-5.0), [4.0](Upgrading-to-Version-4.0), [3.0](Upgrading-to-Version-3.0).

## Getting help

* [Troubleshooting](Troubleshooting): common errors and how to fix them.
* [Report a problem or request a feature](https://github.com/samvera/bulkrax/issues)
