Each imported record has a visibility that decides who can see it. This page explains how to set visibility in a CSV, how to import embargoes and leases, and what happens when a row leaves visibility blank.

_Embargo and lease import is available in Bulkrax 8.1 and later._

**On this page**

* [Visibility values](#visibility-values)
* [When the visibility cell is blank](#when-the-visibility-cell-is-blank)
* [Importing embargoes](#importing-embargoes)
* [Importing leases](#importing-leases)
* [Collections and file sets](#collections-and-file-sets)
* [When a row fails](#when-a-row-fails)

# Visibility values

Put one of these in the `visibility` column:

| Value | Shown in the repository as |
|---|---|
| `open` | Public |
| `authenticated` | Institution (signed-in users) |
| `restricted` | Private |
| `embargo` | An embargo; see [Importing embargoes](#importing-embargoes) |
| `lease` | A lease; see [Importing leases](#importing-leases) |

# When the visibility cell is blank

A row with no visibility, or a CSV with no `visibility` column, gets the visibility chosen on the importer form (Guided Import Step 2, or the **Visibility** field on the advanced form). A value in the CSV always wins over the importer's setting.

# Importing embargoes

An embargo keeps a record at one visibility until a date, then changes it. Fill in all four columns:

| Column | Value |
|---|---|
| `visibility` | `embargo` |
| `embargo_release_date` | The date the embargo ends, written `yyyy-mm-dd`. It must be in the future. |
| `visibility_during_embargo` | `restricted`, `authenticated` or `open` |
| `visibility_after_embargo` | Usually `open` or `authenticated` |

| source_identifier | title | visibility | embargo_release_date | visibility_during_embargo | visibility_after_embargo |
|---|---|---|---|---|---|
| thesis_1 | My Thesis | embargo | 2027-06-01 | restricted | open |

# Importing leases

A lease makes a record visible until a date, then restricts it. Fill in all four columns:

| Column | Value |
|---|---|
| `visibility` | `lease` |
| `lease_expiration_date` | The date the lease ends, written `yyyy-mm-dd`. It must be in the future. |
| `visibility_during_lease` | `open`, `authenticated` or `restricted` |
| `visibility_after_lease` | Usually `authenticated` or `restricted` |

# Collections and file sets

* **Collections** accept `open`, `authenticated` or `restricted`. They cannot have an embargo or lease.
* **File sets** imported as their own rows take their work's access. A `visibility`, embargo or lease on a file set row is not applied in Bulkrax 10.0. To change a file's access, edit the file set in the repository after the import.

# When a row fails

Bulkrax passes these values to the repository, which checks them when it saves the record. A row with a date in the past, a missing date, or a visibility value not in the lists above fails, and its entry shows the repository's error, such as "must use a future date". Fix the row and run it again; see [Fixing failed rows](Importers-User-Interface#fixing-failed-rows).
