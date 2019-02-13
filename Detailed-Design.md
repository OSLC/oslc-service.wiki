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
* the starting service provider catalog describing the OSLC domains and services the server should be configured with,
* configuration information for the underlying database, and
* any other configuration information that might be specific to the application. 
Configuration information for Express itself is in `config/express.js`. This contains the setup for other Express middleware components for authentication, logging, body parsing, entity body compression, session management, dynamic document processing, and static document access. The `express.js` config file includes OSLC middleware services just like any other Express middleware:
```
    module.exports = function() {
        var app = express();
        app.use(oslcService(env));
        return app;
    }
```
`app.use(oslcService(env));` configures the OSLC services and sets the express routes for any LDPCs and discovery resources that are defined by the configuration information.

### Key features

oslc-service supports the following features:
- Supports OSLC v2 and v3
- Supports containers that define root LDPCs for projects and any supported OSLC domains (oslc-cm, oslc-rm, oslc-qm, oslc-am)
- OSLC Discovery (both LDPC Link header based discovery and using OSLC discovery resources)
- Create, Read, Update and Delete OSLC resources for any domain using LDP services
- Resource preview
- Delegated dialogs for creation and selection of OSLC resources with default dialogs derived from domain vocabularies and resource shape constraints
- Query Capability that enables OSLC queries on resources
- Creation Factory that allows users to POST resources corresponding to a Resource Shape
- Dynamically configured at startup based on a service provider catalog RDF configuration file
    - supported domains with dynamic configuration based on chosen domain vocabularies and shapes
    - default root containers (created if missing)
    - root LDPCS (create any that are missing on startup)
- Implemented as an `Express.js` middleware component to exploit dynamic and asynchronous capabilities of JavaScript and Node
- Provides an architecture for implementing OSLC adapters to existing data sources:
    - Utilizes an LDP API for LDP capabilities and persistence of resources as needed
    - Implemented on a abstract storage capability where concrete implementations provide adapters for other data sources (similar to Lyo Designer ConnectorManager.java)

Future features:
- Actions and Automation
- Tracked Resource Set

The rest of this Wiki contains notes on the implementation of, and documentation for the use of oslc-service.

### Governance

oslc-service, like all the OSLC4JS projects is Open Source software using the Apache v2 license. 
- [OSLC/oslc-service](https://github.com/OSLC/oslc-service) GitHub Project: provides source code management
- [Wiki](https://github.com/OSLC/oslc-service/wiki) This Wiki: provides project design and detailed documentation
- [Issues](https://github.com/OSLC/oslc-service/issues): used for project and issue management
- [npm package](https://www.npmjs.com/) The Node module is published as an npm package
- install with `npm install oslc-service`

## [[ High Level Design | High Level Design ]]

oslc-services is an express middleware component that can be used to add OSLC capabilities on resources in an Express.js application. 
![OSLC4JS Architecture](https://github.com/OSLC/oslc-service/blob/master/public/images/iot-server-arch.png)

The implementation of ldp-service cannot be a simple delegation to adapter middleware since the interaction between ldp-service and its required storage services does not fit a simple chain of command pattern. For example, creating a new resource and adding it to container involves multiple interactions depending on how the LDPC is implemented. So ldp-service uses an abstract storage.js services interface to specify its storage service requirements, and then different storage service implementations implement this abstract interface. 

Like ldp-service, the implementation of the oslc-service needs flexible access to LDP services and the database. There are cases where the implementation of an OSLC capability/service requires getting the resource and then processing the result. There are other cases where it doesn’t (mostly the CRUD operations). So the interaction between oslc-service, ldp-service and the storage services can be complex and also does not follow a simple chain of command pattern.

The implementation of an OSLC capability by oslc-service could:
1. Delegate whatever it can to ldp-service, especially the CRUD resource operations
2. Access storage services directly to implement some things such as Query Capability that are not part of LDP
3. Combine the two since ldp-service exposes its CRUD methods into reusable functions that it calls to implement its own express middleware. These functions could also be called by other services like oslc-service that need similar capability, but have to make additional response modifications.  

There can be many ldp-service instantiations on different storage services used by the same oslc-server. Since oslc-service also depends on storage services (for resource preview, attachments, OSLC 2.0 discovery resources, OSLC query, selective properties), then it is oslc-service that will instantiate the storage services for a particular route, providing that implementation to the ldp-service it uses.

## [[ Persistence Strategy ]]

oslc-service defines an abstract storage.js module that specifies its generic storage services needs. This abstract module can be instantiated for concrete implementations on specific data sources such as Apache Jena, supported by ldp-service-jena. Adaptors for other data sources would provide concrete implementations that instantiate this ldp-service/storage.js module.

Any user of oslc-service will need to specify the storage services concrete implementation in the env.storageService configuration parameter. This allows an application to establish different routes to different oslc-service instances using different data sources.

## [[ Configuration | Configuration ]]

Use config.json to specify the configuration information that will be loaded by env.js. For example::
```
{
	"scheme": "http",
	"host": "localhost",
	"port": 3000,
	"context": "/",
	"storageImpl": "ldp-service-jena",
	"jenaURL": "http://localhost:3030/univ/"
}
```
The config properties are:
* scheme - http or https
* host - the host name
* port - the http port
* context - the root URI pathname for LDP resources serviced by this configuration. Other context roots could use a different storageImpl.
* storageImpl - the concrete implementation of the storage.js services to use (e.g. `ldp-storage-jena`)
* jenaURL - for `ldp-storage-jena`, the URL of the Fuseki TDB dataset that provides the graph database to use. For example, ./fuseki-server --config=../config-univ.ttl starts the Fuseki server using the dataset in the config-univ.ttl file. 


env.js is responsible exploring the environment and the config.json file to set the application's env configuration properties including:
* listenHost - host for this app: environment or config.host
* listenPort - port for this app: environment or config.port
* scheme - for appBase and ldpBase
* host
* port
* context - LDP root URI pathname
* appBase - config scheme://host:port
* ldpBase - config scheme://host:port/context - used only to initialize the root container in the example MongoDB database if it doesn't already exist. Simply creates an LDP BasicContainer at the ldpBase URL. This assumes the database has to have a root container, which could have been created by a PUT to an empty repository, or from OSLC discovery information used to initialize a ServiceProviderCatalog as a BasicContainer.

ldpBase would often be a BasicContainer in the database that is the root of the containment hierarchy for a particular data source. If this resource doesn't exist in the data source, it should be created, perhaps as part of storage.init(env, callback)

The app.js or express.js express configuration file would typically set the following routes:
1. `express.static(__dirname + '/public')` to serve static HTML pages from ./public folder
2. route to fill in `req.fullURL = env.appBase + req.originalUrl`. appBase is the scheme//host:port from the env/config information.
3. Route to fill in `req.rawBody` which is used in the LDP service PUT and POST methods to read the entity request body.
4. Initializes the db storage services, if there were no errors:
    1. initializes the `app.use(ldpService(env))` - 
        * moved to db.init(): attempts to db.get the root container and attempts to create it if it doesn't exist
        * sets app.route(env.context + '*') , env.context is the ldpBase URL path name. Meaning the req.originalUrl is what matched this pathname, not the fullURL
        * provides all the route.http methods (route.get(function(req, res, next), etc.) these all end in req.end(), and never call the route next() function.
    2. initializes the vis services(app, env) - In the sample app index.html resource, every HTTP operation calls a refresh() function that calls visualize which does a GET on /v to get the JSON representation for d3 and redraws the graph, and gets the resource to update its content. 
        * adds a route: app.get('/v', function(req, res, next) {
        * uses the db storage service to read all the triples, converts them into a JSON representation that can be consumed by http://d3js.org/d3.v3.min.js 
    3. the LDP and VIS services are on different routes (typically /r and /v) so only one of them will ever actually return anything. It is the index.html file that calls both of them to refresh its page.
5. route to handle errors - writes an error to the console, and does res.send(500, 'Something broke!');

## [[ Authentication | Authentication ]]

Authentication would typically be supported by Express middleware components such as [passport.js](http://www.passportjs.org). Any server that wants to integrate with the IBM jazz.net applications would need to provide a jazz.net rootservices document, and minimally support OAuth1.0a.

## [[ OSLC and LDP CRUD Resource Operations | ResourceOperations ]]

These operations cannot be handled by ldp-service alone because the OSLC 3.0 Link and Prefer headers for resource preview need to be included and handled. Here are the things that need to be handled:
* OPTIONS, HEAD or GET response include Accept=application/x-oslc-compact+xml for resources that support resource preview
* These same methods also include Link: <resource-compact-url>; rel="http://open-services.net/ns/core#Compact". The compact URL could be something like resource-url?compact or resource-url/compact, whatever the server wants. Note that LDPCs could also have compact representations.
* GET with Accept=application/x-oslc-compact+xml returns Content-Type==application/x-oslc-compact+xml for resources with Compact representations 
* GET with Prefer: return=representation; include="http://open-services.net/ns/core#PreferCompact" includes the compact representation in line with the resource representation.

POST
POST response should include a Link header for the Compact representation of the created resource: Link: <resource-compact-url>; rel="http://open-services.net/ns/core#Compact"; anchor="resource-url"

For POST operations to create new resource (perhaps using the creationFactor URI or an LDPC URI), the oslc-service could modify the request to use a specific kind of LDPC container. However, this implementation assumes:
1. all resources are created in LDPC BasicContainers (there is no attempt to use LDPC to implement specific OSLC Domain link types using DirectContainers).
2. ServiceProviderCatalog, ServiceProvider and Service are all LDPC BasicContainers that have additional rdf:types to support OSLC 2.0 discovery. This corresponds to IBM CE tools:
    1. ServiceProviderCatalog - the root container referenced in the rootservices providerServices elements
    2. ServiceProvider - corresponds to a Project Area
    3. Service - a container for different types of resources owned by the tool and contained in a project area
As a result, once these LDPCs are setup, the oslc-service can just forward the POST request to ldp-service.

 As you can see, these OSLC specific headers and entity response bodies are deeply coupled with LDP headers and content. This prevents oslc-service from using ldp-service in a simple express middleware chain of responsibility pattern.

The oslc-v3-sample implementation Sam and Steve did in Java implements a single set of REST services for OSLC V3. These services (re)implement whatever LDP capabilities are needed to support that server’s needs. For example, it only uses BasicContainers so there’s no implementation of DirectContainers.

### Exploring oslc-service and ldp-service integration

So how should oslc-service be implemented if it can't simply reuse ldp-service middleware in a chain of responsibility?

First let's explore Express.js a bit more. 

There is no way to specify an express middleware route based on Link or Accept headers. The GET on a route needs to check the Accept header (with req.accepts or req.format) and do what is needed.

Express middleware functions can perform the following tasks:
* Execute any code 
* Make changes to the request and the response objects that will be available to the next middleware function
* End the request-response cycle with something like res.send(), res.sendStatus(), res.writeHead(), res.end(), etc.
* Call the next middleware in the stack.

The Express request-response lifecycle through middleware routing is as follows:
￼
1. The first middleware function in the pipeline will be invoked to process the request
2. Each middleware function may end the request by sending response to client, or invoke the next middleware function by calling next(), or hand over the request to an error-handling middleware by calling next(err) with an error argument
3. Each middleware function receives input in the req and res arguments as the result of previous middleware function
4. If the request reaches the last middleware in the pipeline, we can assume a 404 error

This is a strict chain of command/responsibility pattern.

But oslc-service design indicates that ldp-service capabilities may not be used only in a simple chain of command. Rather an oslc-service request needs to interleave ldp-service method calls in its implementation in order to reuse its LDP capabilities. So how are oslc-service and ldp-service integrated? There are two options:
1. Refactor ldp-service into a reusable API and Express middleware component
2. Implement all oslc-service middleware functions using storage.js services directly, reproducing only those parts of LDP that are needed specifically for the features this oslc-service supports.

ldp-service could be reimplemented so that all its ldpService.get(), etc. methods are public, but only set res.ldpStatus and res.ldpResource (an IndexedFormula) properties on the express middleware function's response argument. This recognizes that these ldp-services may be reused outside a simple chain of command pattern.

Then an ldp-service could provide router.get(). etc methods that call their own ldpService.get() methods and handle the serialization and res.send() of the result in order to also provide a middleware component that can be used in other contexts.

oslc-service could then call ldpService.get() to get partial results in res.ldpResource, and then finish up. ldpService.get() could be called before or after other oslc-service code as needed.

The serialization code to convert the IndexedFormula to the output representation could also be exposed as public methods in ldpService since this is reusable code.

Pros:
* LDP implementation is flexible and reusable for other services that like OSLC could be built on LDP
* No duplicated LDP code
* Different oslc-service implementations could use LDP differently, say using DirectContainers instead of BasicContainers.

Cons:
* Lots of coupling between oslc-service and ldp-service (but that is how the OSLC standard is specified)
* There may be cases there the ldp-service API doesn't fit well with the needs of oslc-server, making the API less reusable
* Additional code in ldp-service to provide the API and middleware functions.

Alternatively oslc-service could follow the same approach as oslc-v3-sample, and just clone whatever LDP capabilities it needs for its own use, and not rely on ldp-service middleware at all.

Pros:
* Simple, stand-alone oslc-service implementation that doesn't need to deal with all the complexity of LDP, it only implements that part of LDP needed to support its particular design
* No dependency on ldp-service - but then storage.js would need to be refactored into a separate module to be used by oslc-service and ldp-service if they are to be common
* No need to have storage.js be consistent across oslc-service and ldp-service as they are decoupled. oslc-service can have a storage.js that understands OSLC query for example.
* All the OSLC spec clauses are implemented in the same module, so the request-response lifecycle is clear and simple.

Cons:
* There would be a lot of LDP code replicated in oslc-service, especially for handling Link headers and paging. (But oslc-service would probably need to implement OSLC 2.0 paging anyway).

Which approach should be used?

OSLC Core 3.0 leverages LDP to formalize the resources that an OSLC server provides. This reduces the variability of OSLC servers by having predictable resource formats (Turtle and JSON-LD) so that applications can understand the state of the resource representation, and how to find the links to other potentially interesting resources by leveraging RDF. 

However, an OSLC server is not required to be a general purpose LDP server. Rather an OSLC server needs to decide how it organizes and implements its resources. OSLC servers are required to support LDPCs for resource containment, but they are not required to support any LDPC container (BasicContainer, DirectContainer, IndirectContainer), they are only required to support the container they need. This is also true of an LDP server. 

So while an OSLC server needs to be implemented in a manner that is informed by and compatible with LDP as specified in the MUST, SHOULD and MAY conformance clauses in the OSLC Core 3.0 spec, an OSLC server need not be a generic, full-featured LDP server. Instead, it only needs to implement that part of LDP that is required to provide its services in a manner that is compatible with the OSLC Core 3.0 specification. In fact, generic LDP capabilities in an OSLC server could cause problems because the server would not for example recognize IndirectContainers that a client might create. 

For this reason, and many of the pros and cons listed above, I think the oslc-service should be implemented independently of ldp-service, allowing users to create apps that use these middleware components through routes as they wish, but not coupling the two together.

This will allow oslc-service to be implemented simply, implementing only those parts of LDP that are needed to meet the conformance criteria in the OSLC Core 3.0 specification, and not providing additional LDP capabilities that would complicate the oslc-service, or create containers it doesn't need or can't use.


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

When an oslc-server server starts up, it reads a service config.json file that provides the server configuration information including:
```
{
    "scheme": "http",
    "host": "localhost",
    "port": 3000,
    "context": "/r",
    "storageImpl": "ldp-service-jena",
    "jenaURL": "http://localhost:3030/univ/",
    "services": path.resolve("./config/defaultServices.json"),
}
```
The config information could also reference a ServiceProviderCatalog that configures the (initial) services for the server. This file could be a JSON-LD file that defines the ServiceProviderCatalog, ServiceProviders and Services for the server, using OSLC 2.0 discover to specify the initial configuration of the repository. 

A server could support updates to the service providers and services while it is running, possibly adding new ServiceProvider BasicContainers to organize different resources.

On startup, the oslc-server could read the config.json file, gets the ServiceProviderCatalog file, reads the JSON-LD and then ensures the service providers, services, and and all the creation factory LDPC URIs, etc. in the services document exists and creates them if they are not.

The service could merge the service provider information with the current server configuration. It does not need to delete any existing services that no longer appear in the ServiceProviderCatalog because that could loose data. Instead it is expected that an admin with sufficient access rights would use a console to manage old catalogs, an admin app could be provided that supported deleting or archiving old LDPCs, or they would simply be retained for compatibility with older apps.

The ServiceProviderCatalog, ServiceProvider and Service resources are LDPCs that are stored in persistent store with the properties specified in the config catalogs.

The IBM Jazz apps specify the services provide by a server in their rootservices resource, including the ServiceProviderCatalogs. This contains ServiceProvider entries for all the service providers, typically one for each project area.

This allows the services to be configured differently for each LDPC.

The @id’s in the catalogs are relative to the server. The full URL is added when the server is configured so that the stored resources have fully qualified URIs, without having to hard code that information in the spa.json or serviceProvider.json files.

The initial or default ServiceProviderCatalog could have one default service provider representing a generic LDPC that could be used for anything. Others could created dynamically by POSTing to create a new ServiceProvider LDPC. But the sample server could support the OSLC CM 3.0 and OSLC RM 2.1 vocabularies and shapes. Users could create their own folders in this root LDPC representing whatever organization of resources they want. 

The default configuration should create a default LDPC the user can use for experimenting to create resources. POST can be used to create other LDPCs.

For example, RTC uses different LDPC/folder/creation factory for each change request type. 

An oslc-server could use a single root LDPC for all ChangeRequests, and Requirements and allows any subtype to be created in that folder. Subtypes are discovered from the OSLC CM vocabulary. Servers could then organize the resources by function into sub-LDPCs instead of having type-specific LDPCs.

For example. RTC supports creation factories for:
* ChangeRequest (these are all usages of ChangeRequest - another way of depicting subtypes using dcterms:type not rdf:type, The RTC admin UI allow creating and updating these usages and providing additional properties and editors) 
    * adoption
    * task
    * impediment
    * defect
    * planItem
    * retrospective
    * epic
    * drafts
    * buildtrackingitem
* SelectionDialog 
    * default
    * requirementsChangeRequest
    * task
    * defect
    * planItem
* CreationDialog
    * task
    * requirementsChangeRequest
    * planItem
    * defect, default (in the same oslc:Dialog as multiple usages)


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