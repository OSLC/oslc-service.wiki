OSLC utilizes Discovery to find Services available to the user.

Discovery can be static/up-front, or dynamic/incremental. Dynamic sets link headers on an OPTIONS, HEAD or GET method on a resource. Static actually GETs a ServiceProviderCatalog, or ServiceProvider resource. This oslc-service supports both OSLC 2.0 and OSLC 3.0 discovery.

The kinds of things that can be discovered are:

* Creation Factory: Service.creationFactory or Accepts: POST on an LDPC. All creation factory URIs are LDPC BasicContainers in order to unify OSLC 2.0 and OSLC 3.0 discovery 
* Creation and Update constraints
* Resource preview
* Delegated Dialog
* Authentication