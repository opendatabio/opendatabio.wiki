# OpenDataBio API and R client

The OpenDataBio API is being designed to allow for a programatic use of the OpenDataBio data. Its purpose is to allow for easy querying of the database and easy data importation, through a [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)-inspired interface.

A [client for this API](https://github.com/opendatabio/opendatabio-r) is being developed in R. Its purpose is double: to serve as a client, implementing the full capabilities of the OpenDataBio API, and to illustrate the API capabilities so that other clients can be easily built.

## The API call breakdown

A call to the OpenDataBio API has four independent pieces: the HTTP verb, the base URL, the endpoint and zero or more parameters. 

- The HTTP verb is one of `GET`, `POST`, `PUT`, `DELETE`, etc, and is related to the action that you want to accomplish. Currently, only `GET` and `POST` verbs are allowed, for querying the database and importing data, respectively. If you need to update or delete a record, please visit the web interface. The R client has functions for generating `GET` and `POST` requests, such as `odb_get_taxons()` and `odb_post_taxons()`.

- The base URL is the URL used to access your OpenDataBio server, plus "/api". For the OpenDataBio development server, that means <http://opendatabio.ib.usp.br/opendatabio/api>

## API versions

The OpenDataBio API follows its own version number. This means that the client can expect to use the same code and get the same answers regardless of which OpenDataBio version that the server is running. All changes done within the same API version should be backward compatible. Versioning