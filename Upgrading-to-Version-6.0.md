What to do when upgrading an application to Bulkrax 6.0. The [6.0.0 release notes](https://github.com/samvera/bulkrax/releases/tag/v6.0.0) list every change.

# Upgrade steps

1. Update the gem and run the migrations (`bundle update bulkrax --conservative`, then `bin/rails db:migrate`).
2. **Check custom object factory code.** The Solr field used to look up records by source identifier is now configurable (the mapping's `search_field`). Code that creates a `Bulkrax::ObjectFactory`, or overrides its `initialize` or `search_by_identifier`, must accept the new `work_identifier_search_field` argument.

Applications without custom object factory code need no changes.
