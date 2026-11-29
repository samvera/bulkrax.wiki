What to do when upgrading an application to Bulkrax 7.0. The [7.0.0 release notes](https://github.com/samvera/bulkrax/releases/tag/v7.0.0) list every change.

# Upgrade steps

1. Update the gem and run the migrations (`bundle update bulkrax --conservative`, then `bin/rails db:migrate`).
2. **Precompile assets** (`bin/rails assets:precompile`), or the new importer and exporter pages do not display correctly.
3. **After deploying, run** `bin/rails bulkrax:update_status_messages`. Until it runs, every entry shows the status "Pending". It touches every entry, so it can take a while. The task works on the current database only; in Hyku, run it for every tenant with `bin/rails "tenantize:task[bulkrax:update_status_messages]"`.

# Other changes to check

* **Each importer has its own entries.** An entry now belongs to the importer or exporter that created it, so a new importer no longer takes over an existing importer's entry for the same record.
* **New ways to rerun rows**: Remove and Rerun, the `remove_and_rerun` column, rerunning only failed or pending entries, and rerunning a single entry. See [Fixing failed rows](Importers-User-Interface#fixing-failed-rows).
* **Skipped status**: entries not seen in an import run are marked Skipped.
* Special characters are removed from CSV headers.
