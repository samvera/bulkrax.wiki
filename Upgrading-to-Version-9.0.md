What to do when upgrading an application to Bulkrax 9.0. The [9.0.0 release notes](https://github.com/samvera/bulkrax/releases/tag/v9.0.0) list every change.

# Upgrade steps

1. Update the gem and run the migrations (`bundle update bulkrax --conservative`, then `bin/rails db:migrate`).
2. **After deploying, run** `bin/rails bulkrax:update_status_messages`. Entries now read their status from a stored field; until the task runs, error messages on existing entries do not show. It touches every entry, so it can take a while on large repositories. The task works on the current database only; in Hyku, run it for every tenant with `bin/rails "tenantize:task[bulkrax:update_status_messages]"`.

# Other changes to check

* **Flexible metadata.** Bulkrax 9.0 supports Hyrax's flexible metadata (metadata profiles). See [Repository modes](Repository-Modes).
* **Bootstrap 4.** Bulkrax's views use Bootstrap 4 `card` markup alongside the older `panel` classes. Applications that override Bulkrax views or style them may need to update.

Later 9.x releases added Guided Import (9.4) and its database migrations (9.4.2 and 9.4.3); run `bin/rails db:migrate` after each upgrade.
