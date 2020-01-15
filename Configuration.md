# Bulkrax Configuration

Bulkrax has a range of configuration options. Once the Bulkrax installation has been run (`rails g bulkrax:install`), a configuration file will be added at the following location:

```
# config/initializers/bulkrax.rb
```

Defaults are in place for the various available configurations. To field defaults via the rails console:

```
rails c
# Bulkrax.{name of config} for example:
> Bulkrax.parsers

[
  { name: "OAI - Dublin Core", class_name: "Bulkrax::OaiDcParser", partial: "oai_fields" },
  { name: "OAI - Qualified Dublin Core", class_name: "Bulkrax::OaiQualifiedDcParser", partial: "oai_fields" },
  { name: "CSV - Comma Separated Values", class_name: "Bulkrax::CsvParser", partial: "csv_fields" },
  { name: "Bagit", class_name: "Bulkrax::BagitParser", partial: "bagit_fields" }
]
```

## Parsers

Add a local configuration for parsers to:

* Change the name displayed in the importer create and edit pages.
* Disable a parser, by removing it from the configuration.
* Use a custom form partial to override the display in the importer create and edit pages 
* Add a custom parser

```
# config/initializers/bulkrax.rb

Bulkrax.setup do | config |

  # Remove the QualifiedDC parser
  config.parsers -= { name: "OAI - Qualified Dublin Core", class_name: "Bulkrax::OaiQualifiedDcParser", partial: "oai_fields" }
  
  # Having removed it, add it back with a new name and partial (app/views/bulkrax/importers/_oai_terms_fields.html.erb MUST exist)
  config.parsers += { name: "OAI - DC Terms", class_name: "Bulkrax::OaiQualifiedDcParser", partial: "oai_terms_fields" }
  
  # Add a new parser (Bulkrax::OaiCustomParser must exist at app/parsers/bulkrax/oai_custom_parser.rb)
  config.parsers += { name: "OAI - Custom", class_name: "Bulkrax::OaiCustomParser", partial: "oai_fields" }

end
```

## System Identifier Field

In Bulkrax, the system_identifier_field is set within the configuration to an existing Hyrax field. This field will be used to store the import identifier or the Work or Collection. When the import runs, it checks whether a Work or Collection already exists with that identifier, and if so, it updates that existing item. If it does not, then a new item is created.

The default system_identifier_field is set to 'source'. This can be changed in the local application as follows:

```
# config/initializers/bulkrax.rb

Bulkrax.setup do | config |
  # Use the identifier field (note: identifier must be available on works and collections).
  config.system_identifier_field = 'identifier'
end
```

## Default work type

In the absence of a specified work type in the import data or mappings, specifies a default.

```
# config/initializers/bulkrax.rb

Bulkrax.setup do | config |
  # Supply the work type as a string (ie. wrapped in single or double quotes). The Image work type must exist.
  config.default_work_type = 'Image'
end
```
## Reserved properties

A list of properties that should be considered 'reserved' and will not be overwritten with import data. 

Bulkrax.setup do | config |
  # Add a local reserved property; use strings
  config.reserved_properties += ['person_identifier']
end

## Collection field mapping
## Parent child field mapping
## Default field mapping
## Field mappings
## Import path

The directory to write imports to, prior to import. The default is 'tmp/imports'.

## Export path

The directory to write exports to, prior to download. The default is 'tmp/exports'.

## Server name