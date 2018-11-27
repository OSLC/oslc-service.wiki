Most of this is just HTTP and delegated to the LDP implementation provided by the ldp-service Express middleware component. There may be some OSLC headers that need to be handled.

- If-Match header
- Accept application/ld+json and text/turtle - although these are handled by LDP too.
- Content-Type application/ld+json and text/turtle
- Content defined by OSLC common vocabulary and CM specification for CM domain
- Discovery headers