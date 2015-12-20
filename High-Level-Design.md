# oslc-service design

The oslc-service Express Middleware module provides OSLC capabilities as extensions layered on top of LDP to support point-to-point application integration. This document describes the overall design of the service, including how it is configured, how different OSLC domain vocabularies are supported, the use of ResourceShapes as a means of defining domain element templates for creation, etc.

## Configuration

The configuration of an oslc-service requires the structure of containers and resources that define the server's capabilities. Servers that use the oslc-service add the middleware component with an env argument that provides the configuration information. This argument is also passed to ldp-service to provide its configuration specific information.
> app.use(oslc-service(env));

An OSLC server may choose to support dynamic configuration of available services by allowing incremental update to the configuration information. But such a server will also need to support configuration at startup in order to provide a base set of capabilities. 

Configuration of the oslc-service can be easily accomplished by inverting the OSLC discovery process. The config.js file used to provide defaults to the env.js module can include JSON-LD content specified by OSLC discovery including ServiceProviderCatalog, ServiceProvider and Service resources. When the oslc-server is instantiated it can:
1. Get the OSLC discovery resources from the env argument
1. Use the ldp-service database to create or update LDPCs for the ServiceProivderCatalog, ServiceProvider and Service resources

1. Set all the LDPC properties based on the values in the JSON-LD resources in the env argument.
1. Use the ServiceProvider and Service resource oslc:domain properties to read the vocabularies and ResourceShapes that should be supported
1. Store or update all this information in the MongoDB database for future use.

This allows the configuration of the server to be defined externally in a config file, using standard OSLC resource representations, supports any OSLC domains, and makes it easier for the server to be dynamically reconfigured by just updating these resources with POST and PUT as needed. A server could also provide a means to save the current configuration so that it can be refined further off-line or duplicated in some other server by simply reusing the config.js file.

## Authentication

Eventually use Express middleware passport to support authentication. This should support integration with LDAP or ActiveDirectory as well as possibly an option for the server to use its own user management. This is not a concern for the oslc-service as it will expect authentication to be handled by a prior express middleware module as configured for the server using the oslc-service.

## Supported HTTP methods

This section covers any specific design issues that apply to specific HTTP methods. The design is based on the clauses in the OSLC Core 3.0 specifications.

A number of HTTP methods including OPTIONS, HEAD and GET require discovery information to be included in Link headers on every request. This discovery information can be refactored into a separate method for reuse across the HTTP methods, and simply reads the properties of the request LDPC from the database and creates the OSLC Link headers.

### OPTIONS

### HEAD

Same as GET but doesn't return any response entity body.

### POST

### GET

Calls HEAD, then sets the response entity body. 

Handles Accept header: Supported Content-Type includes: HTML, RDF/XML, Turtle and JSON-LD.

### PUT

### DELETE