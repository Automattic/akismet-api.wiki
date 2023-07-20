## Specification

The spec doesn't include an Authentication section, because it isn't currently possible to describe API key authentication with a key included in the request body. See https://github.com/OAI/OpenAPI-Specification/issues/2419.

## Code generation

When generating a PHP SDK using [OpenAPI Generator](https://github.com/OpenAPITools/openapi-generator), we noted the following:

* The additionalProperties in the response for the /key-sites endpoint are not correctly interpreted. This means that data keyed by month (e.g. 2023-07) may not be shown in the response.
