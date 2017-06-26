Core objects are: [[Location]], [[Taxon]], [[Plant]] and [[Voucher|Plant]].

These entities are considered "Core" because each of them may have associated [[Measurements|Trait]].

The parent-child relations of some objects are done using the Nested Set Model for hierarquical data, on library [[Laravel-NestedSet|https://github.com/lazychaser/laravel-nestedset]].

The entities related to the Core Objects are [[Identification]], [[Trait]] (with Categories and Measures) and [[Image|Auxiliary Objects]].

## Polymorphic relations
Some of the foreign keys used in these objects, as well as in Traits, are mapped using [[Polymorphic relations|https://laravel.com/docs/5.4/eloquent-relationships#polymorphic-relations]]. These are indicated in the model by having a field ending in "_id" and a field ending in "_type". For instance, a [[Voucher|Plant]] may be related to a marked [[Plant]] or to a [[Location]]. Examples: if one particular Voucher is related to the plant n. 213, the "parent_id" of this voucher will be 213, and the "parent_type" will be "App\Plant". If another Voucher is related to Location n. 12, its "parent_id" will be 12, and its "parent_type" will be "App\Location".