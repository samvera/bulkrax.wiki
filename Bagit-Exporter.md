A BagIt export writes each work as a [BagIt](https://www.rfc-editor.org/rfc/rfc8493) bag: a folder with the work's files, its metadata, and checksums that let anyone confirm nothing was lost or changed. Use it to move records to another repository or to preserve them. This page explains what a bag contains and how to import it again. To create an export, see [Exporters User Interface](Exporters-User-Interface) and choose **Bagit** as the Export Format.

**On this page**

* [What the export contains](#what-the-export-contains)
* [Round tripping](#round-tripping)

# What the export contains

The download is a ZIP of bags, one bag for each exported work. Each bag holds:

* `data/`: the work's files.
* `metadata.csv`: the work's row, plus rows for its file sets and its collections when those are part of the export. Laid out as in a [CSV export](CSV-Exporter).
* `metadata.nt`: the same work's metadata as RDF (N-Triples).
* Manifests with SHA-256 checksums of every file.

Choose **Metadata and Files** for a BagIt export; a bag without its files is of little use. A large export is split into several ZIPs.

**Include Thumbnails?** adds the work's thumbnail to `data/` and a `thumbnail_file` column to `metadata.csv`. That column cannot be imported again.

# Round tripping

A BagIt export can be imported again with the [BagIt Importer](BagIt-Importer#re-importing-a-bagit-export): upload the export's ZIP, with **Metadata file name** `metadata.csv` and **Metadata Format** CSV. Each work's row carries its `id` and `source_identifier`, so the import updates the same works instead of creating copies. Changes made to `metadata.csv` before importing are applied. The bag's files are attached to the work again, alongside the files it already has, so re-import bags only to move records to another repository, not to update metadata in place. For in-place metadata changes, use a [CSV round trip](CSV-Exporter#round-tripping).
