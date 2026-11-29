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

* [Customizing Bulkrax](Customizing-Bulkrax): changing each row's metadata, custom matchers, Guided Import checks, custom parsers and entries, and every extension point.
* [How an import runs](https://github.com/samvera/bulkrax/wiki/Bulkrax::ImporterJob-Overview): each job, queue and retry, with a [flowchart](Importer-process-flowchart).
* [JSON API](JSON-API) and [Command Line Interface](CLI): what works without the web interface in Bulkrax 10.0.
* [Status Info entity relationship diagram](ERD-Status-Info): how statuses are stored.

## Upgrading and older versions

* [Release notes](https://github.com/samvera/bulkrax/releases): what changed in every version.
* Upgrade guides: what to do when upgrading to each major version: [10.0](Upgrading-to-Version-10.0), [9.0](Upgrading-to-Version-9.0), [8.0](Upgrading-to-Version-8.0), [7.0](Upgrading-to-Version-7.0), [6.0](Upgrading-to-Version-6.0), [5.0](Upgrading-to-Version-5.0), [4.0](Upgrading-to-Version-4.0), [3.0](Upgrading-to-Version-3.0).

## Getting help

* [Troubleshooting](Troubleshooting): common errors and how to fix them.
* [Report a problem or request a feature](https://github.com/samvera/bulkrax/issues)
