# Project setup

**Prerequisites**
* Maven installed
* Java installed
* Adobe public profile added to local maven settings - see Adobe documentation on [setting up project locally](https://docs.adobe.com/content/help/en/experience-manager-learn/foundation/development/set-up-a-local-aem-development-environment.html#install-apache-maven).

## AEM Project Archetype
One of the ways to set up AEM project is to use maven [AEM Project Archetype](https://github.com/adobe/aem-project-archetype) (recommended by Adobe).

Creating a new project can be done with command like (check out plugin documentation to learn about all options that can be customized):
```
mvn -B archetype:generate \
 -D archetypeGroupId=com.adobe.granite.archetypes \
 -D archetypeArtifactId=aem-project-archetype \
 -D archetypeVersion=23 \
 -D aemVersion=6.4.0\
 -D appTitle="My Site" \
 -D appId="mysite" \
 -D groupId="com.mysite" \
 -D frontendModule=general \
 -D includeExamples=n
```

This will generate a project structure similar to this:
```
|--- aem-guides-wknd/
	|--- all/
	|--- core/
	|--- ui.apps/
	|--- ui.content/
	|--- ui.frontend /
	|--- it.launcher/
	|--- it.tests/
	|--- pom.xml
	|--- README.md
	|--- .gitignore
```
* `core` - Java bundle containing all core functionality like OSGi services, listeners or schedulers, as well as component-related Java code such as servlets or request filters.
* `ui.apps` - contains the `/apps` parts of the project, ie JS&CSS clientlibs, components, and OSGi configs
* `ui.content` - contains structural content and configurations like editable templates, metadata schemas (/content, /conf)
* `ui.tests` - Java bundle containing JUnit tests that are executed server-side. This bundle is not to be deployed onto production.
* `ui.launcher` - contains glue code that deploys the ui.tests bundle (and dependent bundles) to the server and triggers the remote JUnit execution
* `ui.frontend` - (optional) contains the artifacts required to use the Webpack-based front-end build module.
* `all` - this is an empty Maven module that combines the above modules into a single package that can be deployed to an AEM environment.

## Documentation
* [Project set up - Adobe Documentation](https://docs.adobe.com/content/help/en/experience-manager-learn/getting-started-wknd-tutorial-develop/project-setup.html)
* [Maven archetype](https://github.com/adobe/aem-project-archetype)