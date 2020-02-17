# Command Line Interface (CLI)

Bulkrax has a CLI for creating and updating Importers. The CLI uses the JSON API.

## Enabling the CLI

When the bulkrax install generator (with `rails g bulkrax:install` is run, two files are added to the local application. Both files are required for the CLI.

```
- bin/importer
- config/bulkrax_api.yml
```

## Authorization

Authorization for the JSON API is via a token. The application should set the token as an environment variable called BULKRAX_API_TOKEN.

The CLI passes the token to the API in an option called --auth_token. This is **required**.

## Help

Use the following command to view help for the CLI.

```
> bin/importer --help
```

## Create an Importer

```
bin/importer --name "My Import" --parser_klass Bulkrax::CsvParser --commit "Create and Import" --import_file_path /data/tmp/import.csv --auth_token 12345
```

## Update an Importer

```
bin/importer --importer_id 1 --commit "Update and Re-Import (update metadata only)" --import_file_path /data/tmp/import.csv --auth_token 12345
```

## Options

```
  --name
    definition: Name for the Importer
    required: true
  --admin_set_id
    definition: AdminSet ID
  --parser_fields
    definition: Contains additional information which varies depending on the parser
    type: container
  --rights_statement
    definition: Supply a URI from the application rights statements
    required: false
    valid_values: ["http://rightsstatements.org/vocab/InC/1.0/", "http://rightsstatements.org/vocab/InC-OW-EU/1.0/", "http://rightsstatements.org/vocab/InC-EDU/1.0/", "http://rightsstatements.org/vocab/InC-NC/1.0/", "http://rightsstatements.org/vocab/InC-RUU/1.0/", "http://rightsstatements.org/vocab/NoC-CR/1.0/", "http://rightsstatements.org/vocab/NoC-NC/1.0/", "http://rightsstatements.org/vocab/NoC-OKLR/1.0/", "http://rightsstatements.org/vocab/NoC-US/1.0/", "http://rightsstatements.org/vocab/CNE/1.0/", "http://rightsstatements.org/vocab/UND/1.0/", "http://rightsstatements.org/vocab/NKC/1.0/"]
  --override_rights_statement
    definition: Override any existing rights statements: 1 for yes | 0 for no
    valid_values: [0, 1]
    required: false
  --import_file_path
    definition: Path to the import file - required for CSV and BagIt only
    required: ["Bulkrax::BagitParser", "Bulkrax::CsvParser"]
  --selected_files
    definition: Used by browse everything to retrieve files from cloud URLs
    required: false
  --metadata_file_name
    definition: Filename used for metadata files - required for BagIt only
    required: ["Bulkrax::BagitParser"]
  --metadata_format
    definition: RDF or CSV - required for BagIt only
    required: ["Bulkrax::BagitParser"]
    valid_values: ["Bulkrax::RdfEntry", "Bulkrax::CsvEntry"]
  --set
    definition: The OAI setSpec - required for OAI only
    required: ["Bulkrax::OaiParser"]
  --collection_name
    definition: The OAI setName - required for required for OAI only
    required: ["Bulkrax::OaiParser"]
  --parser_klass
    definition: Parser name eg. Bulkrax::CsvParser
    required: true
    valid_values: ["Bulkrax::CsvParser", "Bulkrax::BagitComplexParser"]
  --limit
    definition: Number of records to import; blank for all
    required: false
  --frequency
    definition: ISO 8601 Durations Daily; Monthly; Yearly; Once (on save)
    required: false
    valid_values: ["P1D", "P1M", "P1Y", "PT0S"]
  --field_mapping
    definition: See bulkrax/lib/bulkrax.rb for further information
    required: false
  --user_id
    definition: ID of the User creating the Importer
    required: false
  --base_url
    definition: Base URL for the Endpoint - required for OAI Only
    required: ["Bulkrax::OaiParser"]
  --commit
    definition: Commit Message
    required: true
    valid_values: ["Create", "Create and Import", "Update Importer", "Update Importer", "Update and Re-Import (update metadata and replace files)", "Update and Harvest Updated Items', 'Update and Re-Harvest All Items", "Update and Re-Import (update metadata only)", "Update and Import (importer has not yet been run)"]
  --auth_token
    definition: Authentication token. Required for JSON requests only.
    required: true
```