This page explains what happens, step by step and job by job, when an import runs in Bulkrax 10.0. It is for developers customizing Bulkrax and administrators diagnosing imports that stall or fail.

**On this page**

* [Overview](#overview)
* [1. The importer job](#1-the-importer-job)
* [2. One job per row](#2-one-job-per-row)
* [3. Building a row](#3-building-a-row)
* [4. Linking relationships](#4-linking-relationships)
* [5. The importer's status](#5-the-importers-status)
* [Jobs and queues](#jobs-and-queues)
* [Retries](#retries)

# Overview

```mermaid
flowchart TD
    A[Importer saved with Create and Import] --> B[ImporterJob]
    B --> C{valid_import?}
    C -- no --> F([Importer Failed])
    C -- yes --> D[Parser creates an entry per row<br/>collections, then works, then file sets]
    D --> E1[ImportCollectionJob per collection row]
    D --> E2[ImportWorkJob per work row]
    D --> E3[ImportFileSetJob per file set row]
    D -. delete column .-> E4[Delete*Job]
    D -. remove_and_rerun column .-> E5[DeleteAndImport*Job]
    E1 & E2 & E3 --> G[Entry builds metadata<br/>object factory saves the record<br/>pending relationships recorded]
    D -->|5 minutes later| H[ScheduleRelationshipsJob]
    H -->|waits until every entry has a status| I[CreateRelationshipsJob per parent]
    I --> J([Parents and children linked])
```

# 1. The importer job

`Bulkrax::ImporterJob` starts the import. It:

1. Waits (rescheduling itself every 3 minutes) until any files chosen from cloud storage have downloaded.
2. Unpacks the uploaded ZIP into the importer's working folder.
3. Runs the parser's `valid_import?` checks. These are the checks that fail the whole import before any rows run, such as a missing required column or a file missing from the ZIP. A failure here sets the importer to Failed.
4. Calls `Importer#import_objects`, which asks the parser to create the rows' entries and jobs (or, when rerunning existing entries, to rebuild them).
5. Marks entries from earlier runs that this run did not touch as **Skipped**.
6. Records the run's counts, and, for an importer with a frequency other than "Once", schedules the next run.

# 2. One job per row

`ApplicationParser#create_objects` goes through the record types in order: collections, then works, then file sets. For each row it finds or creates a `Bulkrax::Entry`, marks it Pending, and queues one job:

| The row has | Job |
|---|---|
| a true value in `delete` | `DeleteCollectionJob`, `DeleteWorkJob` or `DeleteFileSetJob` |
| a true value in `remove_and_rerun` (or the importer was run with **Remove and Rerun**) | `DeleteAndImportCollectionJob`, `DeleteAndImportWorkJob` or `DeleteAndImportFileSetJob`, delayed 1 minute for works and 2 for file sets |
| anything else | `ImportCollectionJob`, `ImportWorkJob` or `ImportFileSetJob` |

Rows without a source identifier are skipped (unless blank identifiers are filled in) and counted as failed, and an importer's **Limit** stops the loop early. With **Create and Validate**, the jobs run immediately in the same process instead of being queued.

After the rows, the parser queues `ScheduleRelationshipsJob` to run 5 minutes later.

# 3. Building a row

Each import job calls `Entry#build`, which:

1. Builds the row's metadata (`build_metadata`): reads each cell through its field mapping and [matcher](Customizing-Bulkrax#custom-matchers), adds visibility, rights statement and admin set, checks controlled values, and calls [`add_local`](Customizing-Bulkrax#changing-each-rows-metadata-add_local). The result is `parsed_metadata`.
2. Hands `parsed_metadata` to the configured object factory (`Bulkrax.object_factory`), which finds the existing record (by `id`, then by the work identifier) and updates it, or creates a new one. The Valkyrie factory saves through Hyrax's transactions and the work type's form; the ActiveFedora factory saves through Hyrax's actor stack. See [Repository modes](Repository-Modes).
3. Records each parent and child named in the row as a **pending relationship**, to be linked later.
4. Sets the entry to Complete, or to Failed with the error.

Most errors fail the row at once; see [Retries](#retries) for the exceptions.

# 4. Linking relationships

Relationships are linked after the records exist, so a row can name a parent that appears later in the CSV.

* `ScheduleRelationshipsJob` checks whether any of the importer's entries has no status yet. If so, it checks again 5 minutes later, as long as it takes. Otherwise it queues one `CreateRelationshipsJob` (or the class in `config.relationship_job_class`) for each parent in the importer's latest run.
* `CreateRelationshipsJob` finds the parent and each of its pending children and links them: a collection gains members, a work gains child works and file sets. Each linked relationship is removed from the pending list.
* If a parent or child cannot be found, the job tries again 10 minutes later, up to 5 times in all. After the last try it records the error on the parent's entry. If the parent itself does not exist, there is no entry to record it on, and nothing reports the failure (see [Troubleshooting](Troubleshooting#relationships-are-missing)).

# 5. The importer's status

After each row's job finishes, `Importer#record_status` updates the importer: still Pending while rows are queued, then **Complete**, **Complete (with failures)** if any row failed, or **Failed with Invalid Records** if rows were skipped for having no source identifier. An import that fails as a whole, for example in `valid_import?`, is **Failed** with the error.

# Jobs and queues

| Job | Queue |
|---|---|
| `ImporterJob`, `Import*Job`, `Delete*Job`, `CreateRelationshipsJob`, cloud file downloads | The ingest queue (`config.ingest_queue_name`) |
| `DeleteAndImport*Job` | `import` |
| `ScheduleRelationshipsJob` | `default` |
| `ExporterJob`, `ExportWorkJob` | `export` |

Workers must listen to all of them; see [Installing and enabling Bulkrax](Installing-and-Enabling-Bulkrax#background-jobs-and-queues).

# Retries

In Bulkrax 10.0 most row errors are final: the entry is marked Failed and is not retried. The exceptions are:

| Situation | What happens |
|---|---|
| A work row's collections are not created yet | `ImportWorkJob` tries again 1 minute later, up to 3 times. |
| A file set row's parent work is not found yet | `ImportFileSetJob` tries again after a growing wait, up to 5 attempts, then fails the row. |
| A relationship's parent or child is not found | `CreateRelationshipsJob` tries again every 10 minutes, up to 5 times. |
| Cloud files are still downloading | `ImporterJob` waits 3 minutes and tries again. |

Lock errors (`Hyrax::LockManager::UnableToAcquireLockError`) are not retried; run the failed entries again. To rerun rows, see [Fixing failed rows](Importers-User-Interface#fixing-failed-rows).
