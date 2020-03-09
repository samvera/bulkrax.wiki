# Bulkrax User Interface - Importers

## Creating a new Importer

### Base options

* Name: A free-text name for the Import. This field is required.
* Administrative Set: A Hyrax Admin Set chosen from the provided drop-down. This field is required.
* Frequency: Most commonly used for OAI-PMH, this field is used to specify when the import will be run. The default is 'Once (on save).
* Limit: If a number is provided, only that number of items are imported. This can be used to perform a small test import prior to a full import. If the value is 0 or blank, all items are imported.
* Parser: The Import Parser, eg. CSV, Bagit, XML or OAI-PMH, to use for the import, chosen from the provided drop-down. This field is required. The list of parsers that appear in the drop-down is configurable, please see the [Configuration Guide](https://github.com/samvera-labs/bulkrax/wiki/Configuration) for further information. 

### Parser-specific options

Each parser has a set of fields that are drawn on the form on choosing the parser. The help text on the form should provide guidance on the use of those fields. If it doesn't, please create an [issue](https://github.com/samvera-labs/bulkrax/issues) or submit a Pull Request with improved help text.

### Creating the Importer

Three options are presented
* Create: create the importer but do not run the import at this time.
* Create and Validate: create the importer and run a 'validate_only' import - this option simulates an import but does not create any Works or Collections in Hyrax. It allows you to check for errors, to check metadata mappings and any other configured options prior to continuing to a full import run.
* Create and Import: create the importer and run the import.

