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
## Sticky connections
* ensures that documents for one users all composed on same AEM instance
* it's important for personalized pages and session data (logged in user)
* when using sticky connection reconsider how caching should be implemented to avoid caching user related data

## Dispatcher in front of author
* used to improve authoring performance
* 

## Installing Dispatcher for Apache
* {download dispatcher](https://docs.adobe.com/content/help/en/experience-manager-dispatcher/using/getting-started/release-notes.html)
* put `dispatcher-apache<...>.so` into apache httpd `modules` directory
* copy `dispatcher.any` file to Apache httpd `conf` directory

In `Apache httpd.conf`:
* add `LoadModule dispatcher_module modules/dispatcher-apache<...>.so`
* configure dispatcher configuration like `DispatcherConfig`, `DispatcherLog` and `DispatcherLogLevel`
```
<IfModule disp_apache2.c>
    DispatcherConfig conf/dispatcher.any
    DispatcherLog logs/dispatcher.log 
    DispatcherLogLevel 3 # 3 - debug, 0 - error
    DispatcherDeclineRoot 0
    DispatcherUseProcessedURL 0 # 0 user original url, 1 - uses url processed by handlers triggered before dispatcher (rewrites)
    DispatcherPassError 0 # 0 - errors handled by AEM, 1 - error handled by Apache
    DispatcherKeepAliveTimeout 60
</IfModule>
```
* Set handler:
```
<VirtualHost 123.45.67.89>  
    ServerName www.mycompany.com  
    DocumentRoot /usr/apachecache/docs  
    <Directory /usr/apachecache/docs>  
        <IfModule disp\_apache2.c>  
            SetHandler dispatcher-handler  
        </IfModule>  
        AllowOverride None  
    </Directory>  
</VirtualHost>  
``` 

## Dispatcher configuration
* by default stored in `dispatcher.any` file

### Defining farms
* define how dispatcher should handle specific website and URL
* single farms - all requests handled in same way
* `/farm` property is multi valued

Including config files:
```
/farms
  {
  $include "myFarm.any" # or "farm_*.any" to include all files matching
  }
```

Environment variables can be used: 
```
/renders {
  /0001 {
    /hostname "${PUBLISH_IP}"
    /port "8443"
  }
}
```
### Client Headers
* `/clientheaders`
* defines which headers will be passed from client to AEM
* list must contain all headers that will be passed (if customization needed)

```
/clientheaders
  {
  "CSRF-Token"
  "X-Forwarded-Proto"
  "referer"
   ...

  }
```

### Virtualhosts
* list of all hostname/URI compintations that Dispatcher accepts for this AEM instance (farm)
* `*` as wildcard
* [scheme]host[uri][*] format

```
  /virtualhosts
    {
    "www.myCompany.com"
    "www.mySubDivison.*"
    }
```

All requests:

```
   /virtualhosts
    {
    "*"
    }
```

Matching a virtualhost
* starts from lowest farm and goes up
* starts with top virtual host and goes down
* First virtual host that matches scheme, host and uri is used
* If non found then first match host is used
* if non found then topmost virtualhost in topmost farm is used (default one should be first vhost in first farm)

### Enabling Secure Sessions - /sessionmanagement
* under `/famrs` property
* in `/cache` the `/allowAuthorized` must be stet to `0`
* used along with CUGs - to make pages login protected

```
/sessionmanagement 
  { 
  /directory "/usr/local/apache/.sessions" # required - directory where sessions are stored
  /encode "md5" #(default to md5, can be hex)
  /header "HTTP:authorization" # (optional), header (HTTP: prefix), or cookie (COOKIE: prefix) that defines where authorization info is stored
  /timeout "800" #(optional number of seconds that will cause the session to expire after not being used)
  }
```
### Page renderers
* `/renders` property defines the AEM instance that will be used to render actual content
Options:
* `/receiveTimeout` - number of milliseconds that the response can take, default value is 10 minutes, 504 if reached while parsing response headers, incomplete HTML will be removed in case it was reached while the response body is read (cache will be deleted)
* `/secure` - if set to "1" then use HTTPS to communicate with AEM

```
/renders
  {
    /myRenderer
      {
      # hostname or IP of the renderer, "127.0.0.1" if aem is running on same machine
      /hostname "aem.myCompany.com"
      # port of the renderer
      /port "4503"
      # connection timeout in milliseconds, "0" (default) waits indefinitely
      /timeout "0"
      }
  }
```
#### Providing multiple AEM publish instances
* requests will be distributed equally between both machines 
```
/renders
  {
    /myFirstRenderer
      {
      /hostname "aem.myCompany.com"
      /port "4503"
      }
    /mySecondRenderer
      {
      /hostname "127.0.0.1"
      /port "4503"
      }
  }
```
#### Note
* when you have 2 dispatchers make sure that request always go only through one dispatcher - **dispatcher does not handle requests that come from another dispatcher**

# Documentation
* [Dispatcher Overview ](https://docs.adobe.com/content/help/en/experience-manager-dispatcher/using/dispatcher.html)
* [Installing on Apache](https://www.youtube.com/watch?v=f0ky0lYFLmo)