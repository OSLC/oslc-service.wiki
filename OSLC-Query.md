OSLC Query Capability allows the user to search for resources using the syntax specified in [OSLC Query Specification] (http://open-services.net/bin/view/Main/OSLCCoreSpecQuery). 

OSLC assembles SPARQL queries after parsing through the OSLC query syntax including oslc.select, oslc.where, oslc.prefix, oslc.orderBy, and oslc.searchTerms. This syntax is attached to the OSLC Query Base URI and must be URI encoded.

For this service, the OSLC program searches for the resource containing the query base URI indicated in the GET request. If found, the service saves the resource shape in the resource (if any) and parses the query. It checks every variable parsed to see if it's in compliance with the resource shape.

If the parse is successful, the now assembled SPARQL query is sent to the database. A JSON representation of the SPARQL response is sent to the user. If oslc.searchTerms is used, the service counts the number of all the terms in each resource, and returns a list of the resource URI's in order of the number of terms.

