The XML importer creates works from XML metadata files. This page explains what the importer supports and what to put in its form.

XML imports use the [advanced importer form](Importers-User-Interface#advanced-import).

**On this page**

* [XML imports in Bulkrax 10.0](#xml-imports-in-bulkrax-100)
* [What the XML importer supports](#what-the-xml-importer-supports)
* [Laying out the XML](#laying-out-the-xml)
* [Importer form](#importer-form)

# XML imports in Bulkrax 10.0

XML imports do not complete in Bulkrax 10.0:

* A **ZIP** that holds any file other than XML fails at once with "unknown keyword: :path".
* A **single XML file** stays Pending and its background job keeps restarting without creating any records. Ask your administrator to stop the job.

Use the [CSV importer](CSV-Importer) instead until this is fixed. The rest of this page describes how the XML importer is meant to work.

# What the XML importer supports

* It creates and updates **works**. It does not import collections or file sets.
* Records cannot be exported as XML; use [CSV](CSV-Exporter) or [BagIt](Bagit-Exporter) export instead.
* Your administrator decides whether XML appears in the Parser list.

# Laying out the XML

Each record is an XML element, named in the importer form's **Record Element** field. Inside each record, child elements hold the fields, named as your field mappings expect:

```xml
<records>
  <ROW>
    <source_identifier>thesis_1</source_identifier>
    <title>My Thesis</title>
    <creator>Smith, Jane</creator>
  </ROW>
</records>
```

* Every record needs a source identifier element and a title. A record without the source identifier element cannot be read.
* To delete a record, include a `<delete>` element in it, as with the CSV [`delete` column](Interacting-with-Metadata#deleting-records).

# Importer form

Choose **XML** as the parser. The form then asks for:

* **Record Element**: the element name that wraps each record, such as `ROW` in the example.
* **Import Type**:
  * **Single Work per Metadata File**: each XML file is one work; only the first record in a file is read.
  * **Multiple Works per Metadata File**: every record in each file is a work.
* **Visibility**, **Rights Statement** and **Override Rights Statement**: defaults for the imported works. See [Visibility, Embargoes, and Leases](Visibility,-Embargoes,-and-Leases).
* **XML and files to Import**:
  * **Upload a File**: a single XML file, or a ZIP of XML files.
  * **Specify a Path on the Server**: an XML file, or a folder of XML files.
