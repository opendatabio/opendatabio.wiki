# OpenDataBio API and R client

The OpenDataBio API is being designed to allow for a programatic use of the OpenDataBio data. Its purpose is to allow for easy querying of the database and easy data importation, through a [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)-inspired interface. All API requests and responses are formatted in [JSON](https://en.wikipedia.org/wiki/JSON).

A [client for this API](https://github.com/opendatabio/opendatabio-r) is being developed in R. Its purpose is double: to serve as a client, implementing the basic capabilities of the OpenDataBio API, and to illustrate the API capabilities so that other clients can be easily built.

## The API call breakdown

A simple call to the OpenDataBio API has four independent pieces: the HTTP verb, the base URL, the endpoint and zero or more request parameters. 

- The HTTP verb is one of `GET`, `POST`, `PUT`, `DELETE`, etc, and is related to the action that you want to accomplish. Currently, only `GET` and `POST` verbs are allowed, for querying the database and importing data, respectively. If you need to update or delete a record, please visit the web interface. The R client has functions for generating `GET` and `POST` requests, such as `odb_get_taxons()` and `odb_import_taxons()`.

- The base URL is the URL used to access your OpenDataBio server, plus "/api/". For the OpenDataBio development server, that means <http://opendatabio.ib.usp.br/opendatabio/api/>

- The endpoint represents the object or collection of objects that you want to access. E.g., for querying taxonomic names, the endpoint is "taxons".

- The parameters represent filtering and processing that should be done with the objects, and are represented in the API call after a question mark. For instance, to retrieve only valid taxonomic names, end the request with "?valid=1".

The API call exemplified above can be entered in a browser, by using the full URL:

`http://opendatabio.ib.usp.br/opendatabio/api/taxons?valid=1`

It can also be sent from the R client, using:
```R
odb_get_taxons(list(valid=1))
```

For a full documentation of the API endpoints and parameters, check [[API v0 endpoints]].

## API versions

The OpenDataBio API follows its own version number. This means that the client can expect to use the same code and get the same answers regardless of which OpenDataBio version that the server is running. All changes done within the same API version should be backward compatible. Our API versioning is handled by the URL, so to ask for a specific API version, use the version number between the base URL and endpoint, such as:

`http://opendatabio.ib.usp.br/opendatabio/api/v0/taxons`

The API version 0 (v0) is an unstable version. The first stable version will be the API version 1.

## Authentication

Authentication is done using an API token, that can be found in the "API" menu on the web interface. Please note that each token is assigned to a single database user, and should not be shared, exposed, e-mailed or stored in version controls. To authenticate against the OpenDataBio API, use the token in the "Authorization" header of the API request. When using the R client, pass the token to the `odb_config` function:

```R
cfg = odb_config(token="your-token-here")
```

## Possible errors

This should be an extensive list of error codes that you can receive while using the API. If you receive any other error code, please file a [bug report](https://github.com/opendatabio/opendatabio/issues)!

- Error 401 - Unauthenticated. Currently not implemented. You may receive this error if you attempt to access some protected resources but didn't provide an API token.
- Error 403 - Unauthorized. You may receive this error if you attempt to import or edit some protected resources, and either didn't provide an API token or your user does not have enough privileges.
- Error 404 - The resource you attempted to see is not available. Note that you *can* receive this code if your user is not allowed to see a given resource.
- Error 413 - Request Entity Too Large. You may be attempting to send a very large import, in which case you might want to break it down in smaller pieces.
- Error 429 - Too many attempts. Wait one minute and try again.
- Error 500 - Internal server error. This indicates a problem with the server code. Please file a [bug report](https://github.com/opendatabio/opendatabio/issues) with details of your request.