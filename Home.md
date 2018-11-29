## oslc-service: An Express.js Middleware Component for OSLC services

oslc-service is an Express.js middleware component that can be used to provide OSLC services to any Node/Express Web application. oslc-service provides OSLC services by implementing the OSLC capabilities defined in the OASIS OSLC specifications.

A typical Express Web application would include OSLC services using code similar to the following:
```
// The NODE_ENV environment variable is often not properly set, default to development	process.env.NODE_ENV = process.env.NODE_ENV || 'development';
var env = require('./config/env.js');

// Load, configure and initialize the Express module given its configuration
var express = require('./config/express');
var app = express();

app.use(function(err, req, res, next){
  console.error(err.stack);
  res.send(500, 'oslc-server could not handle the request');
});
app.listen(env.listenPort, env.listenHost);
module.exports = app;
console.log('oslc-server running on port:'+env.listenPort);
```
Environment and other configuration information is provided in env.js. This configuration information would usually include:
* the environment in which the application is intended to run (dev, test, production), 
* the service provider catalog describing the OSLC domains and services the server should be configured with,
* configuration information for the underlying database, and
* any other configuration information that might be specific to the application. 
Configuration information for Express itself is in config/express.js. This contains the setup for other Express middleware components for authentication, logging, body parsing, entity body compression, session management, dynamic document processing, and static document access. The express.js config file includes OSLC middleware services just like any other Express middleware:

    module.exports = function() {
        var app = express();
        app.use(oslcService(env));
        return app;
    }
`app.use(oslcService(env));` configures the OSLC services and sets the express routes for any LDPCs and discovery resources that are defined by the configuration information.

### Key features

oslc-service supports the following features:
- Supports OSLC v2 and v3
- Supports projects that contain root LDPCs for projects and any supported OSLC domains (oslc-cm, oslc-rm, oslc-qm, oslc-am)
- OSLC Discovery (both LDPC Link header based discovery and using OSLC discovery resources)
- Create, Read, Update and Delete OSLC resources for any domain using LDP services
- Resource preview
- Delegated dialogs for creation and selection of OSLC resources with default dialogs derived from domain vocabularies and shape constraints
- Query Capability that enables OSLC queries on resources
- Creation Factory that allows users to POST resources corresponding to a Resource Shape
- Dynamically configured at startup based on service provider catalog JSON-LD file
    - supported domains with dynamic configuration based on chosen domain vocabularies and shapes
    - default project (create if missing)
    - root LDPCS (create any that are missing on startup)
- Implemented as an Express.js middleware component to exploiting dynamic and asynchronous capabilities of JavaScript and Node
- Provides an architecture for implementing OSLC adapters to existing data sources:
    - Utilizes ldp-service for LDP capabilities and persistence of resources as needed

Future features:
- Actions and Automation
- Tracked Resource Set


The rest of this Wiki contains notes on the implementation of and documentation for the use of the oslc-service.



### Governance

oslc-service, like all the OSLC4JS projects is Open Source software using the Apache v2 license. 
- [OSLC/oslc-service](https://github.com/OSLC/oslc-service) GitHub Project: provides source code management
- [Wiki](https://github.com/OSLC/oslc-service/wiki) This Wiki: provides project design and detailed documentation
- [Issues](https://github.com/OSLC/oslc-service/issues): used for project and issue management
- [npm package](https://www.npmjs.com/) The Node module is published as an npm package, install with `npm install oslc-service`

## [[ High Level Design | High Level Design ]]

oslc-services is an express middleware component that can be used to add OSLC capabilities on resources in an Express.js application. 
![OSLC4JS Architecture](https://github.com/OSLC/oslc-service/blob/master/public/images/iot-server-arch.png)

The implementation of ldp-service cannot be a simple delegation to adapter middleware since the interaction between ldp-service and its required storage services does not fit a simple chain of command pattern. For example, creating a new resource and adding it to container involves multiple interactions depending on how the LDPC is implemented. So ldp-service uses an abstract storage.js services interface to specify its storage service requirements, and then different storage service implementations implement this abstract interface. 

Like ldp-service, the implementation of the oslc-service needs flexible access to the database. There are cases where the implementation of an OSLC capability/service requires getting the resource and then processing the result. There are other cases where it doesn’t (mostly the CRUD operations). So the interaction between oslc-service, ldp-service and the storage services.

The implementation of an OSLC capability by oslc-service could:
1. Delegate whatever it can to ldp-service, especially the CRUD resource operations
2. Access storage services directly to implement some things such as Query Capability that are not part of LDP
3. Combine the two since ldp-service exposes its CRUD methods into reusable functions that it calls to implement its own express middleware. These functions could also be called by other services like oslc-service that need similar capability, but have to make additional response modifications.  

There can be many ldp-service instantiations on different storage services used by the same oslc-server. Since oslc-service also depends on storage services (for resource preview, attachments, OSLC 2.0 discovery resources, OSLC query, selective properties), then it is oslc-service that will instantiate the storage services for a particular route, providing that implementation to the ldp-service it uses.

## [[ Persistence Strategy ]]

ldp-service defines an abstract storage.js module that specifies its generic storage services needs. This abstract module can be instantiated for concrete implementations on specific data sources such as Apache Jena, supported by ldp-service-jena. Adaptors for other data sources would provide concrete implementations that instantiate this ldp-service/storage.js module.

Any user of ldp-service will need to specify the storage services concrete implementation in the env.storageService configuration parameter. This allows an application to establish different routes to different ldp-service instances using different data sources.

## [[ Configuration | Configuration ]]

## [[ Authentication | Authentication ]]

## [[ OSLC and LDP CRUD Resource Operations | ResourceOperations ]]

These can all be handled by the chain of command pattern, oslc-service doesn’t need to do anything additional to support POST, GET, PUT, DELETE operations. 

For POST operations to create new resource (perhaps using the creationFactor URI or an LDPC URI), the oslc-service could modify the request to use a specific kind of LDPC container. However, this implementation assumes:
1. all resources are created in LDPC BasicContainers (there is no attempt to use LDPC to implement specific OSLC Domain link types using DirectContainers).
2. ServiceProviderCatalog, ServiceProvider and Service are all LDPC BasicContainers that have additional rdf:types to support OSLC 2.0 discovery. This corresponds to IBM CE tools:
    1. ServiceProviderCatalog - the root container referenced in the rootservices providerServices elements
    2. ServiceProvider - corresponds to a Project Area
    3. Service - a container for different types of resources owned by the tool and contained in a project area
As a result, once these LDPCs are setup, the oslc-service can just forward the POST request to ldp-service.

## [[ Selective Properties ]]

There’s a couple of ways this could be done, neither of which is a simple delegation to ldp-service. 
1. GET the full resource, and prune the unselected properties
2. Do a specific query on the storage service to get only the properties requested
#2 is preferred because this could be used internally for efficient creation of Compact resource representations. See Query Capability for additional ideas.

This could be implemented using storage services query method, and would simply not be routed to ldp-service.

## [[ OSLC Discovery | OSLC Discovery ]]

oslc-service extends LDP with:
* LInk relations and response triples to indicate the types of resources that can be created in an LDPC
* Link relations that provide resource shapes to constrain the creation of new member resources

OSLC 2.0 discovery resources can be implemented directly in oslc-service using storage service methods.

## [[ Resource Preview | Resource Preview ]]

oslc-service GET needs to check for Accept=application/x-oslc-compact+xml and then construct a Compact resource for the request URI.

* GET the resource in order to get the title, ideally reusing a storage service query (or selective properties subroutine)
* look to see if the server has an icon for the resource based on its URI and an icons folder, and use a default icon if not
* look to see if there's a smallPreview.ejs file for the resource based on its URI, construct a default reflectively if not including identifier, title, description, creator, created, modifiedBy, modified.
* do the same thing for the large preview but include all properties including anchor tags for link properties with their title and URI.

This could be implemented using storage services query method, and would simply not be routed to ldp-service (no next() call).

## [[ Delegated Dialogs | DelegatedDialogs ]]

Delegated selection and creation dialogs are only applicable to LDPCs. These will correspond to the Service BasicContainers. 

Delegated dialog discovery is through Service creationDialog and selectionDialog properties and `http://open-services.net/ns/core#creationDialog` and `http://open-services.net/ns/core#selectionDialog` Link header relations. 

These are examples of Link relations that are added by oslc-service after ldp-service has added its Link relations. 

## [[ Attachments | Attachments ]]

Attachments are not supported by LDP, so this can be handled by olsc-service through direct use of the storage services. Note however that ldp-service might be useful in implementing attachments by creating a BasicContainer to hold the attachments.

## [[ Implementing the Change Management Domain | CMDomain ]]

OSLC domain vocabularies are implemented through configuration. 
## [[ Using Resource Shapes | ResourceShapes ]]

## [[ Creating Data Source Adapters | CreatingAdapters ]]

## [[ OSLC Query | OSLC Query ]]

ldp-service doean’t support OSLC query, so this would simply be implemented using storage services directly and would not forward to ldp-service.

## [[ OSLC Creation Factory | OSLC Creation Factory ]]

## [[ Resource Paging ]]

oslc-service SHOULD implement Linked Data Platform Paging 1.0, and MAY use OSLC paging (ResponseInfo). This implementation could just use LDP-paging, and would therefore be able to handle it in ldp-service.

### [[ Configuration Management ]]

Not supported initially because it would require storage services with versioning capabilities, and its out of scope for this simple oslc-server.

### [[ Tracked Resource Sets ]]

Not related to ldp-service and could be implemented as a separate service.
