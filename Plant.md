![Plant model](https://raw.githubusercontent.com/opendatabio/datamodel/master/objects.png)

The **Plant** table represents a marked plant. Each plant is identified by a unique combination of location and tag. One **Sample** (with associated table named "Vouchers") represents a herbarium sample, stored in a herbarium. It may have been taken from a marked plant, in which case the "parent_id" of the sample should point to this plant object, but it may also be related to a [[Location]], in which case the "parent_id" of the sample should point to this location. Each sample is identified by a unique combination of collector and number.

The Plant table must specify a [[Location]] object in which it was collected. This Location may be a GPS point (with revelant metadata). In addition to this location, it also may specify a relative position with a local coordinate, which is relative to the Location first point.

The **Collector** table represents collectors for a plant, or additional collectors for a given sample. The primary collector should be specified as "collector_id" in the Samples table, instead of in the Collectors table. In the case of plants, there is no such distinction as the primary collector, so only the Collector table is used.

Each Sample may be stored in several [[Herbariums|Auxiliary Objects]]. Each of these storages may generate an identification number, which should be stored in the Herbarium_Voucher table ("número de tombo").

The date field in the Plant and Sample tables represents the collection date. This date may be incomplete, eg, only the year is recorded. In this case, mark zero for the unknown fields (https://dev.mysql.com/doc/refman/5.7/en/date-and-time-functions.html).

All registered plants should have an [[Identification]] object. Samples should be linked to either a Plant or an Identification.