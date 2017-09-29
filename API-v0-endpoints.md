# Endpoints and parameters 
## v0 - unstable API version

All application endpoints accept the common parameters, described below. They may also accept specific parameters.

## Common parameters

- `limit`: the maximum number of items that should be returned. Example: api/taxons?limit=10
- `fields`: the fields that should be returned in each object. Note that the order in which fields are specified is ignored. See specific documentation for the fields supported by each endpoint. There are two special words for the fields parameters: "simple" (default), which returns a reasonable collection of fields, and "all", which returns all fields. `fields=all` should be used with care, as it may return sub-objects for each object.

## Endpoints

Quick reference:

| Endpoint |  HTTP verb | Description | Specific parameters |
| --- | --- | --- | --- |
| `taxons` | `GET` | List taxonomic names | `level`, `valid`, `external`, `search` | 
| `taxons` | `POST` | Import taxonomic names | see below | 
| `taxons/{id}` | `GET` | Show a specific taxonomic name | none |

### Taxons
The `taxons` endpoints interact with the [[Taxon]] table. Their basic usage is getting a list of registered taxonomic names, or importing new taxonomic names.

- Possible fields: id - database id; name - [[specific name|Taxon]], eg epithet for a species name; fullname - full taxonomic name (eg, including genus name and epithet for species name); level - numeric value for taxonomic level (0 for kingdom, 210 for species); levelName - name of the taxonomic level; valid - 1 for valid names, 0 for invalid names; authorSimple - unified author name; bibreferenceSimple - unified bibliographic reference; externalrefs - external references (see GET parameters below); others.

- `GET` parameters: 
- - `level=number` return only taxons for the specified level
- - `valid=1` return only valid names
- - `external=1` return the Tropicos, IPNI and Mycobank reference numbers. Set `externalrefs` in the field list to return them!
- - `search=string` returns only taxons matching the search string.

- `POST` format:
The data to be imported must be in the request body, formated as JSON. 