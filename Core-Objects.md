Core objects are: [[Location]], [[Taxon]], [[Plant]], [[Voucher|Plant]], [[Sample|Plant]].

All core objects are of the base class "Object". This allows for a single foreign key to handle the different types of relations (such as: a trait can be associated with a location, a taxon, a plant, a voucher or a sample).

Each Object may have an associated note, regarding sampling procedure, location details, etc, and an optional [[BibReference|Auxiliary Objects]]?

Objects are mapped into the "derived" classes, such as Location, by using a [[Polymorphic relation|https://laravel.com/docs/5.4/eloquent-relationships#polymorphic-relations]]. 

The parent-child relations of some objects are done using the Nested Set Model for hierarquical data, on library [[Baum|https://github.com/etrepat/baum]].

The entities related to the Core Objects are [[Identification]], [[Trait]] (with Categories and Measures) and [[Image|Auxiliary Objects]].