What to do when upgrading an application to Bulkrax 10.0. The [10.0.0 release notes](https://github.com/samvera/bulkrax/releases/tag/v10.0.0) list every change.

**On this page**

* [Before upgrading](#before-upgrading)
* [Upgrade steps](#upgrade-steps)
* [After upgrading](#after-upgrading)

# Before upgrading

* **Rails 5.2 or later** is required. See [Installing and enabling Bulkrax: Supported versions](Installing-and-Enabling-Bulkrax#supported-versions).
* **Search the application for `Wings::CustomQueries::FindBySourceIdentifier`.** Bulkrax no longer provides it. Remove or rework any `require` or registration of it.

# Upgrade steps

1. Update the gem and run the migrations:

   ```ruby
   # Gemfile
   gem 'bulkrax', '~> 10.0'
   ```

   ```bash
   bundle update bulkrax --conservative
   bin/rails db:migrate
   ```

2. **Grant permissions.** Bulkrax 10.0 denies all access to importers and exporters until the application grants it. Add `Bulkrax::AbilityBehavior` and the four permission methods to `app/models/ability.rb`, as in [Installing and enabling Bulkrax: Permissions](Installing-and-Enabling-Bulkrax#permissions). Hyku releases built for Bulkrax 10 include these methods.

3. **Give every importer and exporter an owner.** Users other than administrators now see and manage only the importers and exporters they own (`user_id`). Find any without an owner and assign one:

   ```ruby
   Bulkrax::Importer.where(user_id: nil).count
   Bulkrax::Exporter.where(user_id: nil).count
   ```

# After upgrading

* Sign in as a user who is not an administrator, and run one small import and one export.
* **Exports include only records the exporting user can read**, unless the user can administer exporters. An export that used to include everything may now be smaller for some users.
* The new `nested_attributes` and compound metadata mapping options are optional; existing field mappings keep working. See [Configuring Bulkrax: Mapping from objects](Configuring-Bulkrax#mapping-from-objects).
