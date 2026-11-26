A [BagIt](https://www.rfc-editor.org/rfc/rfc8493) bag is a folder of files with checksums that prove nothing was lost or changed in transit. Bulkrax can import bags: each bag holds a metadata file and the data files for a work. This page explains how to lay out bags, what to put in the importer form, and how to make bags.

BagIt imports use the [advanced importer form](Importers-User-Interface#advanced-import); Guided Import is for CSV only.

**On this page**

* [Laying out bags](#laying-out-bags)
* [The metadata file](#the-metadata-file)
* [Importer form](#importer-form)
* [Re-importing a BagIt export](#re-importing-a-bagit-export)
* [Making bags](#making-bags)

# Laying out bags

Put **one work in each bag**. Bulkrax attaches every data file in a bag to every work row in that bag's metadata, so a bag with two works gives both works all of the files.

A single bag:

```
my_bag/
  bagit.txt
  manifest-sha256.txt
  metadata.csv
  data/
    page_1.tif
    page_2.tif
```

Several bags, each one work, in one folder:

```
my_bags/
  thesis_1/
    bagit.txt
    manifest-sha256.txt
    metadata.csv
    data/
      thesis.pdf
  thesis_2/
    (laid out the same way)
```

Bulkrax checks each bag. A folder that is not a valid bag (missing `bagit.txt`, or checksums that do not match) is skipped. If no valid bags are found, the import fails with "No valid bags found".

# The metadata file

* Every bag must use the **same metadata file name**, such as `metadata.csv`. You enter that name in the importer form.
* Put the metadata file at the top of the bag, beside `bagit.txt`. A metadata file inside `data/` is also attached to the work as one of its files.
* The metadata can be **CSV** or **RDF (N-Triples)**.
* A CSV is laid out as for the [CSV Importer](CSV-Importer): `source_identifier`, `title`, and the other fields. It can also hold a collection row, and the work can name the collection in `parents`.
* Do not list files in the CSV's `file` column; the bag's `data/` files are attached automatically.

# Importer form

Choose **Bagit** as the parser. The form then asks for:

* **Metadata file name**: the name of the metadata file in each bag, such as `metadata.csv`.
* **Metadata Format**: **CSV** or **RDF (N-Triples)**.
* **Visibility**, **Rights Statement** and **Override Rights Statement**: defaults for the imported works. See [Visibility, Embargoes, and Leases](Visibility,-Embargoes,-and-Leases) and [Controlled Fields](Controlled-Fields).
* **Bag or Bags to Import**:
  * **Upload a File**: a ZIP containing one bag, or a folder of bags.
  * **Specify a Path on the Server**: a bag, a folder of bags, or a ZIP of either.

# Re-importing a BagIt export

A [BagIt export](Bagit-Exporter) can be imported again. Use **Metadata file name** `metadata.csv` and **Metadata Format** CSV, and upload the export's ZIP.

# Making bags

Many tools create bags, such as the Library of Congress [bagit-python](https://github.com/LibraryOfCongress/bagit-python) command line tool:

```
bagit.py --sha256 my_bag
```

This turns the folder `my_bag` into a bag, moving its contents into `data/`. Then copy the metadata file into the top of the bag, beside `bagit.txt`.
