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
| taxons | GET | List taxonomic names | `level`, `valid`, `external`, `search` | 
| taxons | POST | Import taxonomic names | see below | 
| taxons/{id} | GET | Show a specific taxonomic name | none |