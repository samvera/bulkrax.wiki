The OAI importer harvests records from another repository's OAI-PMH feed and creates a work for each record. It can harvest again on a schedule to pick up changes. This page explains the two OAI parsers, the importer form, and how harvests are updated.

OAI imports use the [advanced importer form](Importers-User-Interface#advanced-import).

**On this page**

* [Dublin Core or Qualified Dublin Core](#dublin-core-or-qualified-dublin-core)
* [Importer form](#importer-form)
* [Thumbnail URL](#thumbnail-url)
* [What a harvest creates](#what-a-harvest-creates)
* [Harvesting again](#harvesting-again)

# Dublin Core or Qualified Dublin Core

Choose the parser that matches the feed's metadata format:

* **OAI - Dublin Core**: for feeds offering simple Dublin Core (`oai_dc`).
* **OAI - Qualified Dublin Core**: for feeds offering qualified Dublin Core (such as `oai_qdc` or `dcterms`).

How the feed's elements map to your repository's fields is set by your administrator. See [Configuring Bulkrax](Configuring-Bulkrax#field-mappings).

# Importer form

* **Frequency**: how often to harvest. **Once (on save)** harvests one time; **Daily**, **Monthly** and **Yearly** harvest again on that schedule, picking up only records that changed.
* **Base URL**: the feed's OAI-PMH address, for example `https://example.edu/oai`.
* **Metadata Prefix**: the format to request, such as `oai_dc`, `dcterms` or `oai_qdc`.
* **Set (source)**: the set to harvest, or **All**. Click **Refresh Sets** after entering the Base URL to load the feed's sets.
* **Visibility**, **Rights Statement** and **Override Rights Statement**: defaults for the harvested works.
* **Thumbnail URL**: optional. The address of each work's thumbnail image. See [Thumbnail URL](#thumbnail-url).

# Thumbnail URL

_This syntax applies to Bulkrax 10.0.3, 9.5.3, 8.2.5 and later._

The Thumbnail URL is either a plain address, used as written for every work, or an address that names fields from each harvested record:

```
https://images.example.org/thumb/{field:dc:identifier}?size=L
https://images.example.org/thumb/{header:identifier | split(":", -1)}?size=L
```

* `{field:NAME}` is the value of an element in the record's metadata, named as it appears in the feed (such as `dc:identifier`).
* `{header:NAME}` is the value of a field in the record's OAI header (such as `identifier`).
* A name may appear only in the path or in a query value. The scheme, host and port must be written out, and the setting must be an `http` or `https` address whether or not it names fields. Each value is URL-encoded for you.
* To use part of a value, add `|` and a transform. Transforms can be chained:

  | Transform | Result |
  |---|---|
  | `split(":", -1)` | Splits on the text given and keeps one piece: `1` is the first piece, `2` the second, `-1` the last, `-2` the one before it. `0` is not allowed |
  | `downcase` | Lowercase |
  | `remove_prefix("oai:")` | Removes the text from the start |
  | `remove_suffix(".jpg")` | Removes the text from the end |
  | `replace("a", "b")` | Replaces every occurrence of the first text with the second |

* A record without the named field is imported without a thumbnail.

**Upgrading from an earlier version:** earlier versions read this setting as Ruby (ERB) code, such as `<%= identifier.split(':').last %>`. That is now rejected, and an OAI importer that still has it fails its entries every time it runs, including scheduled harvests. Before resuming a scheduled harvest, edit each OAI importer and rewrite or clear its Thumbnail URL; `identifier.split(':').last` becomes `{header:identifier | split(":", -1)}`. Saved settings are not changed for you. The [README's migration steps](https://github.com/samvera/bulkrax#migrating-an-existing-oai-importer) have the details.

# What a harvest creates

* Each OAI record becomes a **work**.
* Each harvested set becomes a public **collection**, and its works are added to it.

# Harvesting again

Edit the importer and click **Update Importer** to choose:

* **Update Importer**: save the form only.
* **Update and Harvest Updated Items**: harvest records that changed since the last harvest, and update their works.
* **Update and Re-Harvest All Items**: harvest every record again and update every work. Works are not deleted first.
