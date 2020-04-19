# Example development tasks
A list of example development tasks that an AEM dev should be able to solve.

## Installation and configuration

### Run AEM with custom run mode for given environment
Run mode to be used: `integration`, instance type: `author`

Possible solutions:
* Add `sling.run.modes` parameter to `sling.properties` file under `<aem-install-dir>/crx-quickstart/conf`
* Set `CQ_RUNMODE` env variable to `author,integration` and start AEM with a start script (`<aem-install-dir>/crx-quickstart/bin`)
* Add `-r` parameter to start command: `java - jar quickstart.jar -r author,integration` (can also be -Dsling.run.modes=)