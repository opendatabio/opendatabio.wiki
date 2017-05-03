![Plant model](https://raw.githubusercontent.com/opendatabio/opendatabio/master/datamodel/objects.png)

The **Plant** table represents a marked plant. Each plant is identified by a unique combination of location and tag. One **Voucher** represents a voucher stored in a herbarium. It may have been taken from a marked plant, in which case the "parent_id" of the voucher should point to this plant object, but this is not mandatory. Each voucher is identified by a unique combination of collector and number. One **Sample** represents a sample taken from either a marked plant, a voucher or a location (eg, soil sample). The "parent_id" from the sample should point to the apropriate parent. ATTENTION: should samples have unique identifiers?

The Plant table must specify a [[Location]] object in which it was collected. This Location may be a GPS point (with revelant metadata). In addition to this location, it also may specify either a GPS position (which is suposed to be inside the given location) or a relative position with a local coordinate, which is relative to the Location first point. (ATTENTION: this absolute coordinate has no datum/res??)

The **Collector** table represents collectors for a plant or sample, or additional collectors for a given voucher. The primary collector should be specified as "collector_id" in the Voucher table, instead of in the Voucher_Person table. In the case of plants or samples, there is no such distinction as the primary collector, so only the Collector table is used (TODO: verify!) (TODO: normalize?)

Each Voucher may be stored in several [[Herbariums|Auxiliary Objects]]. Each of these storages may generate an identification number, which should be stored in the Herbarium_Voucher table ("número de tombo").

The date field in the Plant, Voucher and Sample tables represents the collection date. This date may be incomplete, eg, only the year is recorded. In this case, mark zero for the unknown fields (https://dev.mysql.com/doc/refman/5.7/en/date-and-time-functions.html). The helper forms for these entities must allow this.

All registered plants should have an [[Identification]] object. Vouchers should be linked to either a Plant or an Identification.

Samples must have a "type", which can be for example "seeds", "leaves", "soil". The database seed should have some sample types of sample.