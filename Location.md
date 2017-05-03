![Location model](https://raw.githubusercontent.com/opendatabio/opendatabio/master/datamodel/objects.png)

The **Location** table stores **Objects** representing real world locations. They may be countries, cities, conservation units, or points in the surface of Earth. These objects are optionally hierarquical, but most units should have a parent. The main exception to this rule are conservation units, which may span several cities or states, and have a different column for pertaining. Thus, one plot (Location) may have as parent a city, and as uc_id the conservation unit where it belongs. The "level" column should indicate the administrative level of the location, if applicable.

The database seeding should have a list of countries, administrative regions, Brazilian municipalities and conservation units; this will probably be downloaded from www.diva-gis.org.

The Location table also allows the input of the GPS datum and resolution, if known.

Some marked [[Plants|Plant]] have a GPS point associated, but otherwise no location registered. These points should be stored as a Location. (ATTENTION!)

Locations are stored in the database as a Polygon, or a series of lat/long points. The first of these points to be stored is privileged, as it may be used as a reference for relative markings.

A plugin may be written for other Location references, such as plants marked with point-quadrant method.

TODO: plots should have x, y dimension instead of polygons? Sub-plots have start-x, start-y?