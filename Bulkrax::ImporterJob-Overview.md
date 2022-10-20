In [Bulkrax](https://github.com/samvera-labs/bulkrax) we have a primary job: `Bulkrax::ImporterJob`, it handles importing both collections and works via the `Bulkrax::Importer#import_collections` and `Bullkrax::Importer#import_works`.  Below are the two sequence diagrams for performing the `Bulkrax::ImportCollectionJob` and `Bulkrax::ImportWorkJob`

**The Collections**

<details>
<summary>Collection PlantUML</summary>
```plantuml
@startuml
!theme amiga
"Bulkrax::ImporterJob\n\t#perform" -> "Bulkrax::Importer\n\t#import_collections"
"Bulkrax::Importer\n\t#import_collections" -> "Bulkrax::Importer\n\t#parser_class\n\t#create_collections"
"Bulkrax::Importer\n\t#parser_class\n\t#create_collections" -> "Bulkrax::ImportCollectionJob\n\t#perform"
@enduml
```
</details>

![bulkrax-collection-importer-sequence-diagram](https://user-images.githubusercontent.com/2130/197023409-0b12d00b-74e1-46a5-87fd-0a6ff081c905.png)

**The Works**

<details>
<summary>Work PlantUML</summary>
```plantuml
@startuml
!theme amiga
"Bulkrax::ImporterJob\n\t#perform" -> "Bulkrax::Importer\n\t#import_works"
"Bulkrax::Importer\n\t#import_works"  -> "Bulkrax::Importer\n\t#parser_class\n\t#create_works"
"Bulkrax::Importer\n\t#parser_class\n\t#create_works" -> "Bulkrax::ImportWorkJob\n\t#perform"
@enduml
```
</details>

![bulkrax-work-importer-sequence-diagram](https://user-images.githubusercontent.com/2130/197023481-8b7de589-1ee9-49c3-b0c0-414ecc828a5a.png)

Both `Bulkrax::ImportWorkJob` and `Bulkrax::ImportCollectionJob` then rely on the `Bulkrax::Entry` to run.

For imports, we look to `Bulkrax::ImportBehavior`.

<details>
<summary>Bulkrax::ImportBehavior PlantUML</summary>
```plantuml
@startuml
!theme amiga
"Bulkrax::Entry\n\t#build_for_importer" -> "Bulkrax::Entry\n\t#factory"
"Bulkrax::Entry\n\t#factory" <-> "Bulkrax::ObjectFactory\n\t.new"
"Bulkrax::Entry\n\t#build_for_importer" <- "Bulkrax::Entry\n\t#factory" : "returns Bulkrax::ObjectFactory instance"
"Bulkrax::Entry\n\t#build_for_importer" -> "Bulkrax::ObjectFactory\n\t.run!"
"Bulkrax::ObjectFactory\n\t.run!" -> "Bulkrax::ObjectFactory #create or #update"
"Bulkrax::Entry\n\t#build_for_importer" <- "Bulkrax::ObjectFactory\n\t#create or #update"
"Bulkrax::Entry\n\t#build_for_importer" <-> "Bulkrax::PendingRelationship\n\t.create!" : "for parent(s)"
"Bulkrax::Entry\n\t#build_for_importer" <-> "Bulkrax::PendingRelationship\n\t.create!" : "for children"
@enduml
```
</details>

![bulkrax-entry-for-import-diagram](https://user-images.githubusercontent.com/2130/197023526-9a0331f1-f0fe-4789-9421-3f118a793468.png)

Within the `Bulkrax::ObjectFactory` is where [Bulkrax](https://github.com/samvera-labs/bulkrax) connects into Hyrax’s actor stack to perform creates and updates to the Work and Collection objects.
