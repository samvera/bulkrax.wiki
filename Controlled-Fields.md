Some fields only accept values from a fixed list, such as a list of rights statements or licenses. This page explains which fields are controlled, what values they accept, and what to do when a value is rejected.

**On this page**

* [Which fields are controlled](#which-fields-are-controlled)
* [What values to use](#what-values-to-use)
* [Location (`based_near`)](#location-based_near)
* [When a value is rejected](#when-a-value-is-rejected)
* [For administrators](#for-administrators)

# Which fields are controlled

By default Bulkrax checks two fields when it imports a row:

* `rights_statement`
* `license`

Your administrator can add others. Guided Import also checks the controlled fields your repository's work types define, before the import starts.

# What values to use

Use the term's identifier, which for rights statements and licenses is its URI, not its label:

| Field | Use | Not |
|---|---|---|
| `rights_statement` | `http://rightsstatements.org/vocab/InC/1.0/` | In Copyright |
| `license` | `http://creativecommons.org/licenses/by/4.0/` | CC BY 4.0 |

* The term must be **active** in your repository's list. An inactive term is rejected.
* Small differences are corrected for you: a missing trailing `/` is added, and `https` is tried as `http` (and the reverse).
* Ask your administrator for the list of identifiers your repository accepts. The labels appear in the drop-down for the field on a work's edit form.

Rather than repeating a rights statement on every row, you can leave the column out and choose a **Default Rights Statement** on the importer form. **Override Rights Statement** applies it to every row, even rows that have their own.

# Location (`based_near`)

In repositories built on Valkyrie, which includes current Hyku, a `based_near` (location) value must be a URI, such as a GeoNames URI: `http://sws.geonames.org/5128581/`. A place name such as `New York` is rejected with "Values must be valid URIs".

# When a value is rejected

* **During Guided Import validation**, the row shows "'...' is not a recognized term for '...'", sometimes with a "Did you mean" suggestion. The suggestion is a label; replace it with that term's identifier.
* **During the import**, the entry fails with "... is not a valid and/or active authority ID for the ... field". Fix the value and run the row again; see [Fixing failed rows](Importers-User-Interface#fixing-failed-rows).

Guided Import checks a controlled column only when the header is the field's own name, such as `rights_statement`, and checks the whole cell as one value. The import itself still checks every value.

# For administrators

* The controlled fields are set by `qa_controlled_properties` (default `rights_statement` and `license`). A field added there needs a matching Hyrax authority service and a `config/authorities` file.
* The terms come from the repository's authority files, such as `config/authorities/rights_statements.yml` and `config/authorities/licenses.yml`.
* In an application without Hyrax there is no authority service, so any value in a controlled field fails. Remove those fields from `qa_controlled_properties`.

See [Configuring Bulkrax](Configuring-Bulkrax).
