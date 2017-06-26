![Trait model](https://raw.githubusercontent.com/opendatabio/datamodel/master/traits.png)

The **Trait** table represent user defined traits that can be associated with an **Object**. These can refer to a [[Plant]], [[Voucher|Plant]], [[Sample|Plant]], [[Location]] or even [[Taxon]]. Each trait should have a category: quantitative, categorical (qualitative), ordinal, color, text, database object (plus number). Quantitative variables must have a default measurement unit. Helper functions may be defined (TODO: how?) to convert from one unit to another in data import. Categorical traits should be suplemented by a list of categories (including a "Not available"; TODO!); ordinal traits should include the list of categories and the ordinal scale. Each rank should be unique for a trait of ordinal type.

If the variable type is a database object, it should specify which type of object (Taxon, Location, Voucher); it can be used to specify the host of a parasite, for example, by specifying a Plant, or the number of predator insects, by specifying a Taxon and a number.

The Trait definition should include a "export_name" to register the name for which this trait will be converted on exported tables. Export names should be unique.

OBS: the type column should be ENUM! 
TODO: the type column should be a foreign key, to allow plugins for spectral/molecular?

The database seed should include common traits definitions, such as habit, habitat, height and Diameter at Breast Height (DBH).

In the screens that require a trait measurement to be entered, the system should determine the best form object to do so.

The Trait definition should be as specific as needed. The measurement of tree heights using direct measurement or a clinometer, for example, may not be easily converted from each other, and may be stored in different Traits. Thus, it is strongly recommended that the Trait definition field include information such as measurement instrument.

A Trait name, definition, unit and categories may not be updated or removed if there is any measurement of this trait registered in the database. The only exception is that is is permissible to add new categories to categorical (but not to ordinal) variables.

There are two validation measures that can be enforced on Trait measurements: one Trait may have minimun and maximum values, and it may only allow integer values (counting variables may be defined as needing to be integer, with a minimum of zero).

Categorical measurements may be single-select or multiple-select. If a Trait may receive more than one category in a measure, the field "multiple" should be set to true.

The **Measurement** table represents a Trait measurement for a given object. Thus, it needs a trait_id and object_id of the correct type (as specified by the allowed object types in the Trait definition). If the object type is a Taxon, the [[BibReference|Auxiliary Objects]] is mandatory; for Plants, the date and [[Person|Auxiliary Objects]] are mandatory. In all cases, BibReference, date and person_id may be supplied. For quantitative traits, fill in the "value" field; for text and color, the "value_a"; for qualitative and ordinal measures, fill the **Measurement_Category** table. This proccess should validate that categorical Traits that only accept a single selected category should have no more than one category selected per measurement.

TODO: See [[#31|https://github.com/opendatabio/opendatabio/issues/31]]