## Specification

The spec doesn't include an Authentication section, because it isn't currently possible to describe API key authentication with a key included in the request body. See https://github.com/OAI/OpenAPI-Specification/issues/2419.

## Code generation

When generating a PHP SDK using Swagger Codegen, we noted the following:

* The required fields for the spam checking and submission endpoints are not correctly applied. All fields are shown as optional in the code.
* The additionalProperties in the response for the /key-sites endpoint are not correctly interpreted. This means that data keyed by month (e.g. 2023-07) may not be shown in the response. See https://github.com/swagger-api/swagger-codegen/issues/8108.
* The key sites response model returns `Fatal error: Cannot use "parent" when current class scope has no parent`. This can be remedied by replacing `parent::listInvalidProperties()` with `$this->listInvalidProperties()` in lib/model/KeySitesResponse.php. 