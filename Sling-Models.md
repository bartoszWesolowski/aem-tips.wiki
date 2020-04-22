# Sling models
* java classes that can be injected into a HTML code
* used to implement custom business logic (separates logic from presentation)
* OOTB works with OSGi services, request attributes
* simplifies extracting data from the JCR resource 

This header must be added to bundle manifest:

```
<Sling-Model-Packages>
  org.apache.sling.models.it.models
</Sling-Model-Packages>
```
Documentation
* [Sling Models ](https://sling.apache.org/documentation/bundles/models.html)