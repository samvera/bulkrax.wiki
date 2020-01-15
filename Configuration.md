# Bulkrax Configuration

Bulkrax has a range of configuration options. Once the Bulkrax installation has been run (`rails g bulkrax:install`), a configuration file will be added at the following location:

```
# config/initializers/bulkrax.rb
```

Defaults are in place for the various available configurations. 

## Parsers

## System Identifier Field

In Bulkrax, the system_identifier_field is set within the configuration to an existing Hyrax field. This field will be used to store the import identifier or the Work or Collection. When the import runs, it checks whether a Work or Collection already exists with that identifier, and if so, it updates that existing item. If it does not, then a new item is created.

The default system_identifier_field is set to 'source'. This can be changed in the local application as follows:

```
# config/initializers/bulkrax.rb

Bulkrax.setup do | config |
  config.system_identifier_field = 'identifier'
end
```

## Default work type

## Default field mapping
## Collection field mapping
## Parent child field mapping
## Reserved properties
## Field mappings
## Import path
## Export path
## Server name