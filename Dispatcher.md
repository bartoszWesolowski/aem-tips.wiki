# Dispatcher
* Adobe Experience Manager's caching and/or load balancing tool

## Caching methods

### Content updates
* deletes modified files from cache
* deletes all files matching the file path (if .html was invalidated then .json will be too)
* touches `statfile` - updates the timestamp to indicate date of last change
* invalidated files are removed but not replaced immediately

### Auto-invalidation
* invalidates parts of cache without deleting any files - at content update a `statfile` timestamp is changed to reflect last content update
* when request for a file is made Dispatcher checks whether the file is newer then statfile and depending on outcome serves static file or fetches the content from AEM

## Determining whether a document is subject to caching
By default Dispatcher will call AEM in case:
* If the request URI contains a question mark "?". This usually indicates a dynamic page, such as a search result, which does not need to be cached.
* The file extension is missing. The web server needs the extension to determine the document type (the MIME-type).
* The authentication header is set (this can be configured)

# Documentation
* [Dispatcher Overview ](https://docs.adobe.com/content/help/en/experience-manager-dispatcher/using/dispatcher.html)