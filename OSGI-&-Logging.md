# OSGi
[OSGi](https://www.osgi.org/developer/what-is-osgi/) provides the standardized primitives that allow applications to be constructed from small, reusable and collaborative components. These components can be composed into an application and deployed ".

Configuration of OSGi services can be done with:
1. Adobe AEM Web console
2. Configuration Files
3. Content nodes

## Web console configuration
* UI to configure components
* changes are applied immediately to the instance, no matter what the run modes are (changing the run mode will not change the config either)
* path to the config console: `/system/console/configMgr`
* saved config will be applied right away, no restart required
* updates saved in repository as config file under `/apps`, Persistent Identity (**PID**) will be used as file name

 ## Configuration with configuration files
* `.config` files saved in repository under `/apps`
* [config file format](https://sling.apache.org/documentation/development/slingstart.html#default-configuration-format) is not human friendly so it's recommended to use web console to edit those files
* can be saved in content package and applied to other instance
* config file location can be found with a SQL2 query like: `SELECT * FROM [nt:base] AS s WHERE ISDESCENDANTNODE([/apps]) AND contains(*, 'org.apache.sling.jcr.resource.internal.JcrResourceResolverFactoryImpl')`, this would find all configs for Resource Resolver factory, for example file `org.apache.sling.jcr.resource.internal.JcrResourceResolverFactoryImpl.config` with jcr:primaryType `nt:file` and content similar to:
```
# Configuration created by Apache Sling JCR Installer
resource.resolver.required.providernames=["JCR"]
resource.resolver.manglenamespaces=B"true"
resource.resolver.optimize.alias.resolution=B"true"
resource.resolver.vanitypath.blacklist=["/content/usergenerated"]
resource.resolver.vanity.precedence=B"false"
resource.resolver.vanitypath.maxEntries=I"-1"
```

# Logging
