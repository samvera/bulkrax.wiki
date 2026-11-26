The OAI importer harvests records from another repository's OAI-PMH feed and creates a work for each record. It can harvest again on a schedule to pick up changes. This page explains the two OAI parsers, the importer form, and how harvests are updated.

OAI imports use the [advanced importer form](Importers-User-Interface#advanced-import).

**On this page**

* [Dublin Core or Qualified Dublin Core](#dublin-core-or-qualified-dublin-core)
* [Importer form](#importer-form)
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
* **Thumbnail URL**: optional. A URL for each work's thumbnail; it can include values from the record.

# What a harvest creates

* Each OAI record becomes a **work**.
* Each harvested set becomes a public **collection**, and its works are added to it.

# Harvesting again

Edit the importer and click **Update Importer** to choose:

* **Update Importer**: save the form only.
* **Update and Harvest Updated Items**: harvest records that changed since the last harvest, and update their works.
* **Update and Re-Harvest All Items**: harvest every record again and update every work. Works are not deleted first.
