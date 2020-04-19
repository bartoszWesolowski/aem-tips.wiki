# Custom OSGi services 

# Sling Servlets
* extends HttpServlet class
* when it's possible always use resource type to bind servlet to a component

Properties:
* `sling.servlet.resourceTypes` (string or array of strings) - either this or `sling.servlet.paths` must be set to register servlet, if both set Servlet is registered both ways
* `sling.servlet.selectors` - single or multiple string value, if set the first selector int the URL must match value from this property to invoke the servlet (servlet will be invoked if at leas one selector is matched by the first selector in the requested url). This property is only considered for the registration with `sling.servlet.resourceTypes`.
* `sling.servlet.extensions` - similar as selectors - property valid for resourceType servlet, single or multiple value
* `sling.servlet.methods` - by default GET/HEAD, value `*` will bind this servlet to all methods


**Example**

Servlet that will resolve all GET requests with extension `json`, selector `example` for resources with Resource type `aem-examples/path/to/resource/`.

Mapping servlet to a resource type allows to manage permissions to call given servlet by managing permissions on content (permission to resource that has particular resource type). 
```
@Component(service=Servlet.class,
           property={
                   "sling.servlet.methods=" + HttpConstants.METHOD_GET,
                   "sling.servlet.resourceTypes="+ "aem-examples/path/to/resource/",
                   "sling.servlet.extensions=" + "json",
                   "sling.servlet.selectors=" + "example"
           })
@ServiceDescription("Simple Demo Servlet")
public class SimpleServlet extends SlingSafeMethodsServlet {

    @Override
    protected void doGet(final SlingHttpServletRequest req,
            final SlingHttpServletResponse resp) throws ServletException, IOException {
       ...
    }
}

```

**Example**

Servlet that will handle all get requests for path `/bin/test-servlet`. 
Servlet should be register under fixed path in case is is generic - not binded to resources with different resource types
```
@Component(service=Servlet.class,
           property={
                   "sling.servlet.methods=" + HttpConstants.METHOD_GET,
                   "sling.servlet.paths="+ "/bin/test-servlet"
           })
public class SimpleServlet extends SlingSafeMethodsServlet {
...
}
```

**Example 3 - selectors**

Given following servlet definition: 
```
@Component(service=Servlet.class,
           property={
                   "sling.servlet.methods=" + HttpConstants.METHOD_GET,
                   "sling.servlet.resourceTypes="+ "aem-examples/components/structure/page",
               "sling.servlet.extensions=" + "json",
               "sling.servlet.selectors=" + "a",
               "sling.servlet.selectors=" + "b",
               "sling.servlet.selectors=" + "c"
           })
```
This servlet will be used for request that has a `json` extension and the first selector is either `a`, `b` or `c` (assuming that path resolve to a resource with proper resource type), for example:
* `/path/to/resource.a.json`
* `/path/to/resource.b.someSelector.json`
* `/path/to/resource.c.a.someSelector.json`

Following URLs will not work:
* `/path/to/resource.someSelector.a.b.c.json`
* `/path/to/resource.someSelector.a.json`
* `/path/to/resource.a.xml`
* `/path/to/resource.json`

# Documentation
[Sling Servlet documentation](https://sling.apache.org/documentation/the-sling-engine/servlets.html)