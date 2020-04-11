# Client libraries 
* Mechanism to organize and manage CSS and JS files in AEM based projects
* Allows to manage dependencies in an easy manner
* Kept in few files which allows to minimize number of requests, all js files that belongs to clientlib are merged into one file (same for CSS files) - name of the file generated like this will be `<nodenane>.js` and `<nodename>.css`
 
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
* `dependencies` - all client libs that are required by this client lib. The script that includes this client lib will also generate a link to all dependencies
* `embed` - tags of client libraries that will be embedded into this client library (at runtime code generated for this library will also include code of embedded libraries). Embedding code is useful for providing access to libraries that are stored in secured areas of the repository.

There are js and css files under the node. Another part of the client lib is a js.txt (and css.txt) file. Those files define which js/css files merge into the output clientlib. 

**js.txt/css.txt file structure**
The structure of js.txt file:
```
#base=.
file.js
file2.js

#base=mobile
file-mobile.js
```
where base is the relative path to the folder where files are stored. 

To include an image/gif (or any other resource) in the clientlib there must be a ** resources ** folder with the images (without that folder those resources will not be accessible on publish).
## Locating a Client Library
Previously clientlibs were located under `/etc/clientlibs` (which is still supported). Currently it is recommended to keep clientlibs under `/apps` (to locate scripts near to components that use them).

## Overriding Libraries in /lib
Client library folders located below `/apps` take precedence over same-named folders that are similarly located in `/libs` . For example, /apps/cq/ui/widgets takes precedence over /libs/cq/ui/widgets. **When these libraries belong to the same category, the library below /apps is used.**

# Documentation
* [Using Client-Side Libraries](https://docs.adobe.com/content/help/en/experience-manager-65/developing/introduction/clientlibs.html)
* [Client side libraries - WKND tutorial](https://docs.adobe.com/content/help/en/experience-manager-learn/getting-started-wknd-tutorial-develop/client-side-libraries.html)