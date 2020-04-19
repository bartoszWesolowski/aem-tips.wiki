# Example development tasks
A list of example development tasks that an AEM dev should be able to solve.

## Installation and configuration

### Run AEM with custom run mode for given environment
Run mode to be used: `integration`, instance type: `author`

Possible solutions:
* Add `sling.run.modes` parameter to `sling.properties` file under `<aem-install-dir>/crx-quickstart/conf`
* Set `CQ_RUNMODE` env variable to `author,integration` and start AEM with a start script (`<aem-install-dir>/crx-quickstart/bin`)
* Add `-r` parameter to start command: `java - jar quickstart.jar -r author,integration` (can also be -Dsling.run.modes=)


### Create package with configuration for a service with PID `com.day.cq.wcm.core.impl.VersionManagerImpl` with property `versionmanager.createVersionOnActivation=true` for run modes `author` and `publish`:
1. Under /apps/project-dir create two nodes: `config.author` and `config.publish` (sling:Folder)
2. Under each create node `com.day.cq.wcm.core.impl.VersionManagerImpl` of type `sling:OsgiConfig` and add property with correct value

Notes:
* config will be used only if **all run** modes of the directory matches instance run modes
* if multiple the config with **most matching run** modes is used
