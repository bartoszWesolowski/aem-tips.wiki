# Troubleshooting AEM projects

## Logging

### Global Logging

**Apache Sling Logging Configuration**
* PID: `org.apache.sling.commons.log.LogManager`
* Log Level (DEBUG , INFO , WARN , ERROR and FATAL) and Log File , to define the location and log level of the central logging configuration (error.log).
* Number of Log Files and Log File Threshold to define the size and version rotation of the log file. 
* Message Pattern defines the format of the log messages.
![global logging config](https://github.com/bartoszWesolowski/aem-base/blob/master/wiki/images/global-logging-configuration.PNG)

### Creating custom log files
AEM allows to configure separate log file for an individual service. This allows to set logging in individual file, with specific log level, rotation options and message format. Can be helpful for debugging if a different log level is needed for given service. 

To create custom log file either go to the web console and create new entries for Logger Configuration and Logger Writer Factory or create config files in your project repository that will create desired log file when the application is deployed. 
**Apache Sling Logging Logger Configuration (Factory Configuration)**
* Factory PID: `org.apache.sling.commons.log.LogManager.factory.config`
* Log File to define the existence of a log file.
* Number of Log Files to define the version rotation.
* The writer can be used by a Apache Sling Logging Logger Configuration configuration.
* helpful during development; for example, to log TRACE messages for a specific service in a specific log file.
* helpful in a production environment; for example, to have messages about a specific service logged to an individual log file for easier monitoring.

![Logger configuration](https://github.com/bartoszWesolowski/aem-base/blob/master/wiki/images/apache-sling-logging-logger-confoguration-factory.PNG)

**Apache Sling Logging Writer Configuration (Factory)**
* Factory PID: `org.apache.sling.commons.log.LogManager.factory.writer`
* Log File to define the existence of a log file.
* Number of Log Files to define the version rotation.
* Allowed size of log file or rotation scheduler.

![Logging Writer configuration](https://github.com/bartoszWesolowski/aem-base/blob/master/wiki/images/apache-sling-logging-logger-writer-comfiguration.PNG)
### Web log tail
Web console allows to display tail of a log file in the borwser. To do that open web console `SLing -> Log Support`. Then click on desired file name in `Appender` section. This will open an url like: `/system/console/slinglog/tailer.txt?tail=10000&grep=*&name=%2Flogs%2Ferror.log` that will display desired error log. 

## Debbuging
To enable remote debugging AEM needs to be started with the following parameter: 
`agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n` 

Either: 
* add this param to `CQ_JVM_OPTS` system variable and start AEM with start bat or
* add it directly to command that starts aem
* in case of an issue use -nofork switch
 
# Documentation
* [Configuring logging](https://docs.adobe.com/content/help/en/experience-manager-64/deploying/configuring/configure-logging.html)
* [Sling logging](https://sling.apache.org/documentation/development/logging.html)
* [Create custom log file](https://docs.adobe.com/content/help/en/experience-manager-64/deploying/configuring/monitoring-and-maintaining.html#create-a-custom-log-file)