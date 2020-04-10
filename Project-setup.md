# Project set up

Prerequisites:
1. Maven installed
2. Java installed
3. [Adobe profile added to maven settings](https://docs.adobe.com/content/help/en/experience-manager-learn/foundation/development/set-up-a-local-aem-development-environment.html#install-apache-maven)

To set up project use `aem-project-archetype` (group `com.adobe.granite.archetypes`). Example command to set up [Weekend site](https://docs.adobe.com/content/help/en/experience-manager-learn/getting-started-wknd-tutorial-develop/project-setup.html) - adjust all props like site name, aem version accordingly to your needs. 

```
mvn archetype:generate -B \
  -DarchetypeGroupId=com.adobe.granite.archetypes \
  -DarchetypeArtifactId=aem-project-archetype \
  -DarchetypeVersion=22 \
  -DgroupId=com.adobe.aem.guides \
  -Dversion=0.0.1-SNAPSHOT \
  -DappsFolderName=wknd \
  -DartifactId=aem-guides-wknd \
  -Dpackage=com.adobe.aem.guides.wknd \
  -DartifactName="WKND Sites Project" \
  -DcomponentGroupName=WKND \
  -DconfFolderName=wknd \
  -DcontentFolderName=wknd \
  -DcssId=wknd \
  -DisSingleCountryWebsite=n \
  -Dlanguage_country=en_us \
  -DoptionAemVersion=6.4.0 \
  -DoptionDispatcherConfig=none \
  -DoptionIncludeErrorHandler=n \
  -DoptionIncludeExamples=y \
  -DoptionIncludeFrontendModule=y \
  -DpackageGroup=wknd \
  -DsiteName="WKND Site"
```

This command will generate the following project structure:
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

* core - java bundle with OSGi services, component related code
* ui.apps - `/apps`, `/etc` with components definitions, client libs, configs
* ui.content - sample/demo content
* ui.tests - Junit tests that are executed server side (not for production env)
* ui.launcher - contains glue code that deploys the ui.tests bundle (and dependent bundles) to the server and triggers the remote JUnit execution
* ui.frontend.general : (optional) contains the artifacts required to use the general Webpack-based front-end build module.
* ui.frontend.react : (optional) contains the artifacts required when using the archetype to create a SPA projects based on React.
* ui.frontend.angular : (optional) contains the artifacts required when using the archetype to create a SPA projects based on Angular.

## Building and deploying
To build and deploy project use `mvn install` command with one of the following profiles (the default instance that the code will be deployed to is author instance running on localhost:4502).
* `autoInstallBundle` - Install core bundle with the maven-sling-plugin to the felix console
* `autoInstallPackage` - installs `ui.content` and `ui.apps` with `content-package-maven-plugin`
* `autoInstallPackagePublish` - same as autoInstallPackage but installs the package on the publish
* `autoInstallSinglePackage` - Install the `all` content package on author
* `autoInstallSinglePackagePublish` - Install the `all` content package on publish
* `integrationTests`

To change AEM instance port and host use `aem.port` and `aem.host` parameters, for example `mvn clean install -PautoInstallPackage -Daem.port=4503`


# Documentation
* [Project setup - Weekend site](https://docs.adobe.com/content/help/en/experience-manager-learn/getting-started-wknd-tutorial-develop/project-setup.html)
* [AEM Project Archetype](https://github.com/adobe/aem-project-archetype)