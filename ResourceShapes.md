The service uses Resource Shapes as a means to verify resources that are being created, updated, or searched for using OSLC Query. OSLC Services may have a Resource Shape to indicate the types of resources the service will accept.

Each Resource Shape has a set of properties that the service examines to make sure that all resources in requests have the required information. For instance, a Resource Shape may indicate that a property's value must be an integer, or that the value cannot be changed with a PUT or PATCH update.

The service examines shapes through a local 'shape_files' folder. Any shapes that are not in the folder are downloaded as needed.