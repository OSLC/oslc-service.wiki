Develop an OSLC server Node.js module using Express to implement the OSLC3 REST services.

Key features:
- Supports OSLC v2 and v3
- Supports projects that contain root LDPCs for each supported domain (cm, ccm, rm, qm, am)
- Discovery
- Create, Read, Update and Delete LDPCs and OSLC resources for any domain
- Resource preview
- Delegated dialogs for creation and selection of OSLC resources
- Dynamically configured at startup based on config.json file
    - supported domains with dynamic configuration based on chosen domain vocabularies and shapes
    - default project (create if missing)
    - root LDPCS (create any that are missing on startup)
- Implemented as an Express server to exploiting dynamic and asynchronous capabilities of JavaScript and Node
- Uses oslc-client.js as abstract API to implement OSLC3 REST services delegated to data sources through adapter implementations
- Supports two example adapters:
    - LDP.js accessed through HTTP
    - LDP.js accessed directly through binding directly with the implementation

Stretch features:
- Query capability
- Automation
- Tracked Resource Set
