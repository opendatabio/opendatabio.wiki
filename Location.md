![Location model](https://raw.githubusercontent.com/opendatabio/datamodel/master/objects.png)

The **Location** table stores data representing real world locations. They may be countries, cities, conservation units, or points in the surface of Earth. These objects are optionally hierarquical, but most units should have a parent. The main exception to this rule are conservation units, which may span several cities or states, and have a different column for pertaining. 

Thus, one plot (Location) may have as parent a city, and as uc_id the conservation unit where it belongs. The "level" column should indicate the administrative level of the location, if applicable. The administrative levels should be configured **before** importing any data to the database, see the installation guide for details on that.

A conservation unit location should be stored under the appropriate level - a federal UC should have a country as "parent", a state reserve should have a state as "parent", and so on.

The database seeding should have a list of countries, administrative regions, Brazilian municipalities and conservation units; this will probably be downloaded from www.diva-gis.org.

The Location table also allows the input of the GPS datum, if known. If left blank, the location is considered to be stored using [[WGS84|https://en.wikipedia.org/wiki/World_Geodetic_System]]. Currently, there is no built in conversor from other types of data, so the maps displayed may be incorrect.

Some marked [[Plants|Plant]] have a GPS point associated, but otherwise no location registered. These points should be stored as a Location. (ATTENTION!)

Locations may be stored in the database as the following GIS geometry types: POINT, MULTIPOINT, LINESTRING, MULTILINESTRING, POLYGON, MULTIPOLYGON. The recommended geometries are POINT, which represent a simple lat/long point, POLYGON, which represents a boundary consisting on a series of lat/long points, and MULTIPOLYGON, which may be used if the entity is not continuous (e.g., the object representing a Country may have several islands). The first of these points to be stored is privileged, as it may be used as a reference for relative markings.

A plugin may be written for other Location references, such as plants marked with point-quadrant method.

Plots have a special way of reference, as the lat/long coordinate of all vertices may not be known precisely. Thus, plots may include a single GPS point, plus X and Y dimensions. A subplot is a smaller plot inside a marked plot, and must consist of a point marking the start of the subplot, plus X and Y dimensions. If the start of the subplot is not known, it may be stored as a relative position, using the startX and startY columns.

The X, Y, startX and startY columns should be left blank for all Locations except Plots and Subplots, and will be ignored.

*Data access:* [[full users|Interface-and-data-access]] may register new locations, edit locations details and remove locations records that have no associated data. Currently, only GPS points and plots may be removed.