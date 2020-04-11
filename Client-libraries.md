# Client libraries 
* Mechanism to organize and manage CSS and JS files in AEM based projects
* Allows to manage dependencies in an easy manner
* Kept in few files which allows to minimize number of requests
 
## Client library definition
Client library is a node with the following definition:
```
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0" xmlns:jcr="http://www.jcp.org/jcr/1.0"
    jcr:primaryType="cq:ClientLibraryFolder"
    allowProxy="{Boolean}true"
    categories="[aem-examples.base]"
    dependencies="[cq.authoring.editor]"
    embed="[aem-examples.grid]"/>

```
* `jcr:primaryType` must be set to `cq:ClientLibraryFolder`
* `allowProxy` - set to true allows to store clientlibs under `/apps` but deliver the clienlibs over path prefixed with `/etc.clientlibs` to avoid exposing any resource under /apps
* `categories` - an array of tags that client lib can be referred by
* `dependencies` - 
* `embed` - 
# Documentation
* [Using Client-Side Libraries](https://docs.adobe.com/content/help/en/experience-manager-65/developing/introduction/clientlibs.html)
* [Client side libraries - WKND tutorial](https://docs.adobe.com/content/help/en/experience-manager-learn/getting-started-wknd-tutorial-develop/client-side-libraries.html)