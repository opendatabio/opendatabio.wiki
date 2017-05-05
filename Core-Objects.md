Core objects are: [[Location]], [[Taxon]], [[Plant]], [[Voucher|Plant]], [[Sample|Plant]].

All core objects are of the base class "Object". This allows for a single foreign key to handle the different types of relations (such as: a trait can be associated with a location, a taxon, a plant, a voucher or a sample).

Each Object may have an associated note, regarding sampling procedure, location details, etc.

TODO: each Object should have an optional BibReference?

TODO: study whether we should use the Nested Set Model for hierarquical data: http://mikehillyer.com/articles/managing-hierarchical-data-in-mysql/ OR storage procedures to emulate CONNECT BY

Look at https://github.com/etrepat/baum for Nested Set Model implementation.

The entities related to the Core Objects are [[Identification]], [[Trait]] (with Categories and Measures) and [[Image|Auxiliary Objects]].