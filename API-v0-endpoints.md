# Endpoints and parameters 
## v0 - unstable API version
## Common parameters

All application endpoints accept the common parameters, described below. They may also accept specific parameters detailed below. Note that most conditions are combined with an "AND" operator.

- `id=number` return only the specified resource. This can be a list joined by commas. Example: api/locations?id=1,50,124
- `limit`: the maximum number of items that should be returned (must be greater than 0). Example: api/taxons?limit=10
- `fields`: the fields that should be returned in each object. This can be a list joined by commas. Note that the order in which fields are specified is ignored. See specific documentation for the fields supported by each endpoint. There are two special words for the fields parameters: "simple" (default), which returns a reasonable collection of fields, and "all", which returns all fields. `fields=all` should be used with care, as it may return sub-objects for each object. Most objects accept the `created_at` and `updated_at` fields, which return dates. Example: api/taxons?fields=id,fullname,valid

- Notice that some parameters accept an asterisk as wildcard, so "api/taxons?name=Euterpe" will return taxons with name exactly as "Euterpe", while "api/taxons?name=Eut*" will return names starting with "Eut".

## Endpoints

Quick reference:

| Endpoint |  HTTP verb | Description | Specific parameters |
| --- | --- | --- | --- |
| `/` | `GET` | Tests your access | none | 
| `taxons` | `GET` | Lists taxonomic names | `level`, `valid`, `external`, `name`, `root` | 
| `taxons` | `POST` | Imports taxonomic names | see below | 
| `locations` | `GET` | Lists locations | `adm_level`, `name`, `root` | 
| `locations` | `POST` | Imports locations | see below | 
| `jobs` | `GET` | Lists user jobs | `status` | 
| `persons` | `GET` | Lists registered people | `search`, `name`, `abbrev`, `email` | 
| `persons` | `POST` | Imports a list of people | see below | 
| `plants` | `GET` | Lists registered plants | `taxon`, `location`, `project` | 
| `plants` | `POST` | Imports a list of plants | see below | 
| `vouchers` | `GET` | Lists registered vouchers | `number`, `plant`, `location`, `collector`, `taxon`, `project` | 

### Test
The test endpoint may be used to perform connection tests. It returns a "Success" message and the identity of the logged in user.

### Taxons
The `taxons` endpoints interact with the [[Taxon]] table. Their basic usage is getting a list of registered taxonomic names, or importing new taxonomic names.

- Possible fields: id - database id; name - [[specific name|Taxon]], eg epithet for a species name; fullname - full taxonomic name (eg, including genus name and epithet for species name); level - numeric value for taxonomic level (0 for kingdom, 210 for species); levelName - name of the taxonomic level; valid - 1 for valid names, 0 for invalid names; authorSimple - unified author name; bibreferenceSimple - unified bibliographic reference; externalrefs - external references (see GET parameters below); others.

- `GET` parameters: 
- - `level=number` return only taxons for the specified level
- - `valid=1` return only valid names
- - `external=1` return the Tropicos, IPNI and Mycobank reference numbers. Set `externalrefs` in the field list to return them!
- - `name=string` returns only taxons matching the search string. You may use asterisk as a wildcard.
- - `root=number` returns the taxon for the specified id along with all of its descendents
- - Notice that `id`, `search` and `root` should not be combined.

- `POST` format: The data to be imported must be in the request body, formated as a JSON array. Each item in the array must be named, and may contain several fields. A usual request can have the following fields: `name` - taxon full name, `level` - may be the numeric id or a string describing the level (eg, 180 or "genus"); `parent_name` - the taxon's parent full name, `bibreference` - the bibliographic reference in which the taxon was published; `author` - the taxon author's name; `valid` - boolean, true if this taxon name is valid; `mobot` - Tropicos.org id for this taxon; `ipni` - IPNI id for this taxon.

### Locations
The `locations` endpoints interact with the [[Location]] table. Their basic usage is getting a list of registered countries, cities, plots, etc, or importing new locations.

- Possible fields: id - database id; name - location name; fullname - name including all parents (eg, Brazil > São Paulo > Sorocaba); adm_level - numeric value for administrative level (0 for countries, etc); levelName - name of the administrative level; geom - [WKT](https://en.wikipedia.org/wiki/Well-known_text) representation of the location; parent_id - id of the parent location; others.

- `GET` parameters: 
- - `adm_level=number` return only locations for the specified level
- - `name=string` returns only locations whose name matches the search string. You may use asterisk as a wildcard.
- - `parent_id=list` returns the locations for which the direct parent is in the list (ex: parent_id=2,3)
- - `root=number` returns the location for the specified id along with all of its descendents
- - Notice that `id`, `search`, `parent` and `root` should probably not be combined.

- `POST` format: The data to be imported must be in the request body, formated as a JSON array. Each item in the array must be named, and may contain several fields. A usual request can have the following fields: `name` - the location name; `altitude`; `datum`; `adm_level` - must be numeric (0 for countries, 1 for states, and so on, 99 for conservation units, 100 for plots or subplots, 101 for transects, 999 for points); `parent`; `uc`; `notes`; plot dimensions `x`, `y`, `startx` and `starty`; and either `geom` for a WKT representation of the geometry, or `lat` and `long` for latitude and longitude in decimal degrees (use negative numbers for south/west). Notice that if no parent/uc is given, the importation process will attempt to guess them. If you want this fields to remain blank, pass them as 0.

**Bugs:** up to OpenDataBio server version 0.7.2, the `lat`/`long` parameters for importing geometries were incorrectly registered as `x`/`y`. This is fixed on version 0.7.3.

### Jobs
The `jobs` endpoints interact with the [[UserJob|Interface-and-data-access]] table. Their basic usage is getting a list of submitted data import jobs, along with a status message and logs.

- Possible fields: id - database id; status - the status of the job: "Submitted", "Processing", "Success", "Failed" or "Cancelled"; `dispatcher` - the type of the job, eg, ImportTaxons; `log` - the job log messages, usually indicating whether the resources were successfuly imported, or whether errors occurred; others.

- `GET` parameters: 
- - `status=string` return only jobs for the specified status

### People
The `persons` endpoints interact with the [[Person|Auxiliary-Objects]] table. Their basic usage is getting a list of registered people (plant and sample collectors, specialists or database users), with full name, abbreviation and e-mail.

- Possible fields: id - database id; full_name - full name of the person; abbreviation - name abbreviation used by the person; email - registered email address; institution - registered institution; herbarium - name of the herbarium this person is associated with.

- `GET` parameters: 
- - `name=string` return people whose name matches the specified string. You may use asterisk as a wildcard.
- - `abbrev=string` return people whose abbreviation matches the specified string. You may use asterisk as a wildcard.
- - `email=string` return people whose e-mail matches the specified string. You may use asterisk as a wildcard.
- - `search=string` return people whose name, abbreviation or e-mail matches the specified string. You may use asterisk as a wildcard.

- `POST` format: The data to be imported must be in the request body, formated as a JSON array. Each item in the array must be named, and may contain several fields. A usual request can have the following fields: `full_name` - person full name, `abbreviation` - abbreviated name, as used by the person (if left blank, a standard abbreviation will be generated); `email` - an email address, `institution` - to which institution this person is associated; `herbarium` - name or acronym of the herbarium to which this person is associated.

### Plants
The `plants` endpoints interact with the [[Plant]] table. Their basic usage is getting a list of marked plants, or import new ones.

- Possible fields: id - database id; tag - plant tag; fullname - location name and tag; taxonName - taxon name or "Unidentified"; location_id - id of the location; date - date in which the plant was marked; project - name of the project to which this plant belongs; x, y, angle, distance - position relative to the location initial marker; others.

- `GET` parameters: 
- - `taxon=mixed` return only plants for the required taxons.
- - `location=mixed` returns only plants for the required locations.
- - `project=mixed` returns only the plants for the required project.
- - Notice that all search fields (taxon, location and project) may be specified as names (eg, "taxon=Euterpe edulis") or as database ids. If a list is specified for one of these fields, all items of the list must be of the same type

- `POST` format: The data to be imported must be in the request body, formated as a JSON array. Each item in the array must be named, and may contain several fields. A usual request can have the following fields: `location` - the location name or id; `tag`; `project` - name or id; `date`; `notes`; `tagging_team` - names or ids of the tagging team, may be a list; `taxon` - name or id; `identifier` - name or id of the person responsible for identification; `modifier` - modifier for the identification, such as "c.f."; `identification_notes`; `identification_based_on_herbarium` - herbarium name or id; `herbarium_code` - only fill if `identification_based_on_herbarium` is present; `relative_position` - position relative to the location; either `geom` for a WKT representation of the geometry, or `lat` and `long` for latitude and longitude in decimal degrees (use negative numbers for south/west).

### Vouchers
The `vouchers` endpoints interact with the [[Voucher]] table. Their basic usage is getting a list of vouchers.

- Possible fields: id - database id; number - voucher number; fullname - main collector abbreviation and voucher number; parent_type - type of the parent that can be plant or location; parent_id - id of these parent; person_id - id of the main collector; project_id - id of the project; taxonName - taxon name; date - date in which the voucher is collected; others.

- `GET` parameters: 
- - `number=string` returns only vouchers with the required number.
- - `collector=mixed` returns only vouchers with the required main collector.
- - `project=mixed` returns only the vouchers for the required project.
- - `location=mixed` returns only vouchers for the required locations. If `plant` is not requested, it returns only vouchers that has this location as parent. To obtain vouchers of any plant collected at the location add `plant=*` into the request.
- - `plant=mixed` returns only vouchers for the required plants as parent. If `location` is requested, this field is interpreted as `plant_tag` and combined with `location` to identify the parents. Otherwise, this field is interpreted as id's of plants. A special case is `plant=*` without location, that means vouchers with any plant as parent.
- - `taxon=mixed` returns only vouchers for the required taxons. This could be either vouchers referred as parent of the required taxon or vouchers of plants of the required taxons.
- - Notice that some search fields (taxon, location, project and collector) may be specified as names - abbreviation in the case of collector - (eg, "taxon=Euterpe edulis") or as database ids. If a list is specified for one of these fields, all items of the list must be of the same type.