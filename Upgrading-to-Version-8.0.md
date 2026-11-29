What to do when upgrading an application to Bulkrax 8.0. The [8.0.0 release notes](https://github.com/samvera/bulkrax/releases/tag/v8.0.0) list every change.

Bulkrax 8.0 adds support for Valkyrie and for Hyrax 4 and 5. Creating, finding and deleting records moved into a configurable **object factory**.

# Upgrade steps

1. Update the gem and run the migrations (`bundle update bulkrax --conservative`, then `bin/rails db:migrate`).
2. **Choose the object factory** in the Bulkrax initializer:

   ```ruby
   Bulkrax.setup do |config|
     # ActiveFedora (Hyrax 2, 3 and 4, or Hyrax 5 still on ActiveFedora)
     config.object_factory = Bulkrax::ObjectFactory
     # Valkyrie (Hyrax 5)
     # config.object_factory = Bulkrax::ValkyrieObjectFactory
   end
   ```

   See [Repository modes](Repository-Modes) for how the two differ.

# Other changes to check

* Icons changed from Glyphicons to Font Awesome. Applications that override Bulkrax views may need to update icon markup.
* Custom code that subclasses or overrides `Bulkrax::ObjectFactory` should be checked against the new factory interface (`Bulkrax::ObjectFactoryInterface`).
