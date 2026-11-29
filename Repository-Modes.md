Bulkrax works with several kinds of repository, and some behavior depends on which kind you run. This page explains the four setups, how to tell which one you have, and where imports and exports behave differently in each.

**On this page**

* [The four setups](#the-four-setups)
* [Which setup do I have?](#which-setup-do-i-have)
* [Differences that affect imports](#differences-that-affect-imports)
* [Differences that affect files](#differences-that-affect-files)
* [Differences in Guided Import](#differences-in-guided-import)
* [Flexible metadata in more detail](#flexible-metadata-in-more-detail)
* [ActiveFedora and Bulkrax 11](#activefedora-and-bulkrax-11)

# The four setups

| Setup | Object factory | Where a work type's fields come from |
|---|---|---|
| **ActiveFedora** (older Hyrax applications) | `Bulkrax::ObjectFactory` | The model's properties |
| **Valkyrie, flexible metadata off** | `Bulkrax::ValkyrieObjectFactory` | The model's schema (YAML schema files) |
| **Valkyrie, flexible metadata on** (Hyku's usual setup) | `Bulkrax::ValkyrieObjectFactory` | The metadata profile (M3), which can differ by admin set |
| **Without Hyrax** | A factory the application provides | The application's models |

Most of Bulkrax behaves the same in all of them. The rest of this page covers where it does not.

# Which setup do I have?

* `Bulkrax.object_factory` in a Rails console names the factory.
* `Hyrax.config.flexible?` returns true when flexible metadata is on. Hyrax reads it from the `HYRAX_FLEXIBLE` environment variable.
* Hyku 6 and later run Valkyrie; most Hyku installations have flexible metadata on.

Bulkrax itself never reads `HYRAX_FLEXIBLE`. It asks Hyrax for a work type's fields, and Hyrax answers from the schema or from the metadata profile.

# Differences that affect imports

| | ActiveFedora | Valkyrie, flexible off | Valkyrie, flexible on |
|---|---|---|---|
| Which columns are accepted | Columns mapped to the model's properties | Columns mapped to the schema's fields | Columns mapped to fields in the metadata profile for the importer's admin set |
| Finding the record a row updates | Searches Solr for the source identifier (the mapping's `search_field`, or `<field>_sim`) | Queries the database for the work identifier field | Same as flexible off |
| How records are saved | Hyrax's actor stack | Hyrax's transactions, through the work type's form | Same, with the form built for the admin set |
| Required fields | Checked by the model | Checked by the form when the row is saved: a missing value fails the row with "failed_validation - ... can't be blank" | Same, with the fields the profile marks required |
| An `id` that matches no record | The row falls back to its source identifier | The row fails | The row fails |

In every setup, a column mapped to a field the work type does not have is skipped without an error. With flexible metadata, "does not have" depends on the admin set chosen for the importer, because each admin set can use a different part of the profile. See [Troubleshooting: Fields missing from imports or exports](Troubleshooting#fields-missing-from-imports-or-exports).

# Differences that affect files

| | ActiveFedora | Valkyrie (flexible on or off) |
|---|---|---|
| `remote_files` URLs | Downloaded by Hyrax's `ImportUrlJob`, run while the row is imported | Downloaded by Bulkrax while the row is imported |
| **Update and Replace Files** | Each old file is kept as a new version whose content is the "removed" image (`config.removed_image_path`) | Old file sets are deleted and new ones are created |

In Valkyrie repositories, a file set row's own visibility, embargo or lease is not applied in Bulkrax 10.0; the file set takes its work's access.

# Differences in Guided Import

Guided Import works out which fields are required and which use controlled values from the work type's fields:

| | ActiveFedora | Valkyrie, flexible off | Valkyrie, flexible on |
|---|---|---|---|
| Required fields checked | No (cannot be read from the model) | Yes, from the schema | Yes, from the profile for the chosen admin set |
| Controlled values checked | No | Yes | Yes |
| CSV template | Has every field, none marked required | Marks required fields | Built for the chosen admin set's fields |

Without Hyrax, Guided Import and the CSV template are not available.

# Flexible metadata in more detail

With flexible metadata on, the metadata profile is the single source of a work type's fields. For imports this means:

* **The admin set matters.** The importer's admin set decides which part of the profile applies. A column accepted for one admin set may be skipped for another.
* **The field mappings must match the profile.** Bulkrax does not read the mappings from the profile. When the profile gains, loses or renames a field, update the field mappings too (in Hyku, the tenant's `bulkrax_field_mappings` setting).
* **The work identifier field must be in the profile** for every work type, file set and collection (in Hyku, `bulkrax_identifier`). If it is missing, the identifier is not saved, and the next import of the same rows creates duplicates instead of updating.
* **Only works are given the importer's admin set.** Collection rows and file set rows are not, so they use the profile's fields for their type without an admin set context.
* Changes to the profile take effect for imports without restarting the application.

# ActiveFedora and Bulkrax 11

Bulkrax 11 is planned to remove ActiveFedora support, including `Bulkrax::ObjectFactory`. Applications still on ActiveFedora should plan to move to Valkyrie (in Hyrax, through its Valkyrie migration path) before upgrading to Bulkrax 11. The ActiveFedora columns on this page, and the ActiveFedora errors in [Troubleshooting](Troubleshooting#errors-from-activefedora-repositories), apply to Bulkrax 10 and earlier.
