This page is for administrators setting Bulkrax up in an application: adding the gem, giving users permission to import and export, running the background jobs, and switching on optional features. Settings that change how imports behave are on [Configuring Bulkrax](Configuring-Bulkrax).

**On this page**

* [Supported versions](#supported-versions)
* [Installing in a Hyrax application](#installing-in-a-hyrax-application)
* [Installing without the generator](#installing-without-the-generator)
* [Permissions](#permissions)
* [Background jobs and queues](#background-jobs-and-queues)
* [Valkyrie repositories](#valkyrie-repositories)
* [Optional features](#optional-features)
* [Hyku](#hyku)
* [Checking the installation](#checking-the-installation)

# Supported versions

Bulkrax 10.0 is tested with:

* **Hyrax 4.0, 5.0 and 5.2 on Rails 6.1, and Hyrax 5.2 on Rails 7.2.** These are the supported combinations. Ruby 3.3 is tested with all of them, and Ruby 2.7 with Hyrax 4.0.

Two other things are true but are not support:

* **Rails 8.1** has a smoke test only: a small application without Hyrax checks that Bulkrax loads and that its routes and database migrations work. Imports and exports are not tested on Rails 8.1, and it is not tested with Hyrax.
* The gem's own dependency range allows Rails 5.2 up to (not including) 8.2. That range is wider than what is tested.

# Installing in a Hyrax application

Add the gem and run the install generator:

```ruby
# Gemfile
gem 'bulkrax'
```

```bash
bundle install
rails generate bulkrax:install
rails db:migrate
```

The generator:

* mounts the engine in `config/routes.rb`,
* adds Bulkrax's JavaScript and stylesheet to the application's asset manifests,
* creates `config/initializers/bulkrax.rb` and `config/bulkrax_api.yml`,
* adds the permission methods to `app/models/ability.rb`, commented out, for you to fill in (see [Permissions](#permissions)),
* copies `app/models/concerns/bulkrax/has_local_processing.rb`, a hook for your own changes to each imported row (see [Customizing Bulkrax](Customizing-Bulkrax)),
* copies `bin/importer`, a command line script (see [Command Line Interface](CLI)),
* copies the image used when files are replaced (`app/assets/images/bulkrax/removed.png`).

Then set up [permissions](#permissions) and [queues](#background-jobs-and-queues), and, for a Valkyrie repository, the [object factory](#valkyrie-repositories).

# Installing without the generator

The generator expects a Hyrax application (it reads `config/initializers/hyrax.rb` and `app/assets/javascripts/application.js`). Otherwise, install by hand:

```ruby
# config/routes.rb
mount Bulkrax::Engine, at: '/'
```

```
// app/assets/javascripts/application.js, before //= require_tree .
//= require bulkrax/application
```

```
/* app/assets/stylesheets/application.css, before *= require_self */
*= require 'bulkrax/application'
```

```ruby
# config/initializers/bulkrax.rb
Bulkrax.setup do |config|
  # settings from Configuring Bulkrax
end
```

Then run `rails db:migrate`.

# Permissions

From Bulkrax 10.0, nobody can use importers or exporters until the application grants it. Add Bulkrax's rules to `app/models/ability.rb` and decide who may do what:

```ruby
include Bulkrax::AbilityBehavior
self.ability_logic += [:bulkrax_default_abilities]

def can_import_works?
  can_create_any_work?
end

def can_export_works?
  can_create_any_work?
end

def can_admin_importers?
  current_user.admin?
end

def can_admin_exporters?
  current_user.admin?
end
```

* `can_import_works?` and `can_export_works?` let a user create importers and exporters. Users manage only the ones they created.
* `can_admin_importers?` and `can_admin_exporters?` let a user see and manage everyone's.
* All four return `false` unless the application defines them.
* Every importer and exporter must have an owner (`user_id`). Importers and exporters created before Bulkrax 10.0 may need one set.
* Users can export only records they are allowed to read, unless they have `can_admin_exporters?`.

Importing runs as the user who created the importer, so give import permission only to users trusted to create and change records in bulk.

# Background jobs and queues

Imports and exports run as background jobs. Workers must listen to all of these queues:

| Queue | Jobs |
|---|---|
| The ingest queue: `Bulkrax.config.ingest_queue_name`, which defaults to Hyrax's ingest queue (`default` in stock Hyrax), or `import` without Hyrax | Starting an import, importing and deleting rows, linking relationships, downloading cloud files |
| `import` | Deleting and importing a row again (`remove_and_rerun`) |
| `export` | Exports |
| `default` | Scheduling relationship linking |

For Sidekiq:

```yaml
# config/sidekiq.yml
:queues:
  - default
  - import
  - export
```

If jobs never start (importers stay Pending), check that a worker listens to each queue. Relationships are linked a few minutes after an import's records are created, so a short delay there is expected.

# Valkyrie repositories

Repositories that store works with Valkyrie, including Hyku 6 and later, must use the Valkyrie object factory. The generated initializer sets the ActiveFedora one:

```ruby
Bulkrax.setup do |config|
  config.object_factory = Bulkrax::ValkyrieObjectFactory
end
```

Also set the file set and collection classes if they are not `::FileSet` and `Collection` (`config.file_model_class`, `config.collection_model_class`). How the repository types differ is in [Repository modes](Repository-Modes).

# Optional features

* **Guided Import**: set the environment variable `BULKRAX_GUIDED_IMPORTER` to `true`, or `config.guided_import_enabled = true`.
* **Create and Validate** on the advanced importer form: set `SHOW_CREATE_AND_VALIDATE` to `true`.
* **Locking** (recommended when many rows add files to the same work): on by default when `REDIS_HOST` is set.
* **Formats**: remove parsers you do not offer from `config.parsers`. See [Configuring Bulkrax: Parsers](Configuring-Bulkrax#parsers).

# Hyku

Hyku includes Bulkrax and configures most of it. Points specific to Hyku:

* Bulkrax is on unless the environment variable `HYKU_BULKRAX_ENABLED` is `false`.
* **Permissions**: anyone who can deposit works can import and export, managing their own importers and exporters; administrators manage all of them.
* **Guided Import** is turned on per tenant: Dashboard > Configuration > Features > **Include guided import**. The `BULKRAX_GUIDED_IMPORTER` variable is not used.
* **Field mappings** are a per-tenant setting (`bulkrax_field_mappings`) whose defaults match Hyku's default metadata profile. When a tenant's metadata profile changes, update its mappings to match. See [Troubleshooting: Fields missing from imports or exports](Troubleshooting#fields-missing-from-imports-or-exports).
* Import and export files are kept in a subfolder per tenant.

# Checking the installation

1. Sign in as a user with import permission. **Importers** and **Exporters** appear in the dashboard menu.
2. Import a small CSV with one work and one file (see [CSV Importer](CSV-Importer)). The importer should reach Complete and the work should have its file.
3. Export that work from **Exporters** with **Metadata and Files**, and download the ZIP.

If the importer stays Pending, check the [queues](#background-jobs-and-queues). If rows fail, see [Troubleshooting](Troubleshooting).
