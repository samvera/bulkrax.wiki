# Bulkrax User Interface - Importers

## Creating a new Importer

Base options are:

* Name: A free-text name for the Import. This field is required.
* Administrative Set: A Hyrax Admin Set chosen from the provided drop-down. This field is required.
* Frequency: Most commonly used for OAI-PMH, this field is used to specify when the import will be run. The default is 'Once (on save).
* Limit: If a number is provided, only that number of items are imported. This can be used to perform a small test import prior to a full import. If the value is 0 or blank, all items are imported.
* Parser: The Import Parser, eg. CSV, Bagit, XML or OAI-PMH, to use for the import, chosen from the provided drop-down. This field is required. The list of parsers that appear in the drop-down is configurable, please see the [Configuration Guide](https://github.com/samvera-labs/bulkrax/wiki/Configuration) for further information. 


