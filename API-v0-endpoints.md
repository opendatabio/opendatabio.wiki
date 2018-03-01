# Endpoints and parameters 
## v0 - unstable API version
## Common parameters

All application endpoints accept the common parameters, described below. They may also accept specific parameters detailed below. Note that most conditions are combined with an "AND" operator.

- `id=number` return only the specified resource. This can be a list joined by commas. Example: api/locations?id=1,50,124
- `limit`: the maximum number of items that should be returned (must be greater than 0). Example: api/taxons?limit=10
- `fields`: the fields that should be returned in each object. This can be a list joined by commas. Note that the order in which fields are specified is ignored. See specific documentation for the fields supported by each endpoint. There are two special words for the fields parameters: "simple" (default), which returns a reasonable collection of fields, and "all", which returns all fields. `fields=all` should be used with care, as it may return sub-objects for each object. Most objects accept the `created_at` and `updated_at` fields, which return dates. Example: api/taxons?fields=id,fullname,valid

## Endpoints

Quick reference:

| Endpoint |  HTTP verb | Description | Specific parameters |
| --- | --- | --- | --- |
| `/` | `GET` | Test your access | none | 
| `taxons` | `GET` | List taxonomic names | `level`, `valid`, `external`, `search` | 
| `taxons` | `POST` | Import taxonomic names | see below | 
| `locations` | `GET` | List locations | `adm_level`, `search` | 
| `locations` | `POST` | Import locations | see below | 
| `jobs` | `GET` | List user jobs | `status` | 

### Test
The test endpoint may be used to perform connection tests. It returns a "Success" message and the identity of the logged in user.

### Taxons
The `taxons` endpoints interact with the [[Taxon]] table. Their basic usage is getting a list of registered taxonomic names, or importing new taxonomic names.

- Possible fields: id - database id; name - [[specific name|Taxon]], eg epithet for a species name; fullname - full taxonomic name (eg, including genus name and epithet for species name); level - numeric value for taxonomic level (0 for kingdom, 210 for species); levelName - name of the taxonomic level; valid - 1 for valid names, 0 for invalid names; authorSimple - unified author name; bibreferenceSimple - unified bibliographic reference; externalrefs - external references (see GET parameters below); others.

- `GET` parameters: 
- - `level=number` return only taxons for the specified level
- - `valid=1` return only valid names
- - `external=1` return the Tropicos, IPNI and Mycobank reference numbers. Set `externalrefs` in the field list to return them!
- - `search=string` returns only taxons matching the search string.

- `POST` format: The data to be imported must be in the request body, formated as a JSON array. Each item in the array must be named, and may contain several fields. A usual request can have the following fields: `name` - taxon full name, `level` - may be the numeric id or a string describing the level (eg, 180 or "genus"); `parent_name` - the taxon's parent full name, `bibreference` - the bibliographic reference in which the taxon was published; `author` - the taxon author's name; `valid` - boolean, true if this taxon name is valid; `mobot` - Tropicos.org id for this taxon; `ipni` - IPNI id for this taxon.

### Locations
The `locations` endpoints interact with the [[Location]] table. Their basic usage is getting a list of registered countries, cities, plots, etc, or importing new locations.

- Possible fields: id - database id; name - location name; fullname - name including all parents (eg, Brazil > São Paulo > Sorocaba); adm_level - numeric value for administrative level (0 for countries, etc); levelName - name of the administrative level; geom - [WKT](https://en.wikipedia.org/wiki/Well-known_text) representation of the location; others.

- `GET` parameters: 
- - `adm_level=number` return only locations for the specified level
- - `search=string` returns only locations whose name matches the search string.

- `POST` format: The data to be imported must be in the request body, formated as a JSON array. Each item in the array must be named, and may contain several fields. A usual request can have the following fields: `name` - the location name; `altitude`; `datum`; `adm_level` - must be numeric (0 for countries, 1 for states, and so on, 99 for conservation units, 100 for plots or subplots, 101 for transects, 999 for points); `parent`; `uc`; `notes`; plot dimensions `x`, `y`, `startx` and `starty`; and either `geom` for a WKT representation of the geometry, or `lat` and `long` for latitude and longitude in decimal degrees (use negative numbers for south/west). Notice that if no parent/uc is given, the importation process will attempt to guess them. If you want this fields to remain blank, pass them as 0.

**Bugs:** up to OpenDataBio server version 0.7.2, the `lat`/`long` parameters for importing geometries were incorrectly registered as `x`/`y`. This is fixed on version 0.7.3.

### Jobs
The `jobs` endpoints interact with the [[UserJob|Interface-and-data-access]] table. Their basic usage is getting a list of submitted data import jobs, along with a status message and logs.

- Possible fields: id - database id; status - the status of the job: "Submitted", "Processing", "Success", "Failed" or "Cancelled"; `dispatcher` - the type of the job, eg, ImportTaxons; `log` - the job log messages, usually indicating whether the resources were successfuly imported, or whether errors occurred; others.

- `GET` parameters: 
- - `status=string` return only jobs for the specified status