# Troubleshooting

Whilst Errors with Entry build are logged against the db record, erorrs for the Importer are not (yet, this work is imminent). 

The following can be run in the `rails console` to help figure out the status of an Importer.

```

# Find the Importer
> i = Bulkrax::Importer.find(IMPORTER_ID)

# Is the Import valid? 
# If false, check what the valid_import? method is doing to see what might have gone wrong
> i.valid_import?

# View errors on the Importer
> i.last_error

# Get the parser
> p = i.parser

# Get the records to be imported
# If this is empty, check the records method for the parser class
# eg. BagItParser calls metadata_paths
# metadata_paths uses metadata_file_name provided in the form
#   to find all the metadata files in the bag
# if that's wrong, records will end up as an empty array
> p.records

# Try running the import
> if i.collections_created?
>   i.import_works
> else
>   i.import_collections
>   i.import_works
> end

# See if there are entries
> i.entries.count

# Check an entry
> e = i.entries.first
> e.last_error # if this is nil, the entry has run without error

# Re-build an entry
> e.build # if this is successful it should return the work id
> e.save

# Check the metadata
> e.build_metadata
> e.parsed_metadata # parsed_metadata is sent to Hyrax as the attributes hash for work creation/update

# Find the work for the entry
> e.factory.build

# Run the factory
#  the build method will run this
#  running directly like this will surface errors from Fedora/Hyrax for easier troubleshooting
> e.factory.run





```