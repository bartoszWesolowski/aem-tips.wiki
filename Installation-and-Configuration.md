Useful links:
* [Adobe documentation](https://docs.adobe.com/content/help/en/experience-manager-64/deploying/home.html)
# Installing AEM
## Technical requirements
Prerequisites:
* Installed Java Platform, Standard Edition JDK, or other supported Java Virtual Machines
* AEM Quickstart file (jar/war) and license file
* min 5GB of free disk space and min 2GB of memory
* Java 1.8 (AEM 6.4), 1.8 and 11 (AEM 6.5)

Recommended hardware parameters:
 
**TODO**: [Basic info from docs](https://docs.adobe.com/content/help/en/experience-manager-64/managing/managing-further-reference/hardware-sizing-guidelines.html)

## Local installation 
Place AEM jar file and license in same directory
```
<aem-install>/
    cq-quickstart-6.4.0.jar
    license.properties - without this AEM will open we browser that will request license key
```
AEM can be started locally in with GUI environment (by double click on a jar file) or with command line 
```
java -Xmx1024M -jar cq-quickstart-6.4.0.jar
//or 64-bit VM
java -XX:MaxPermSize=256m -Xmx1024M -jar cq-quickstart-6.4.0.jar
```
Starting AEM for the first time will unpack the jar file and install AEM (this might take couple of minutes). 

By default AEM will start and Author instance on port `4502`. This can be changed by arguments passed in the command line or simply by renaming the jar file with the following template
```
Template: cq-<instance-type>-p<port-number>.jar
cq-author-p4502.jar - author on port 4502
cq-publish-p4503.jar - publish on port 4503
```
### Starting and Stopping
Instance can be stopped with GUI or using scripts available in unpacked AEM content under:

`/crx-quickstart/bin/` 

with scripts to `start` and `stop` the instance. There is also a script `status` that reports the status of the instance and a `quickstart` script to configure start information. All scripts available in two versions for shell and Windows.

Start script supports a list of environment variables like `CQ_PORT`, `CQ_RUNMODE`,  `CQ_JARFILE` (and more) that can be used to customize AEM insance, for more details see [Command Line Start and Stop Adobe Documentation](https://docs.adobe.com/content/help/en/experience-manager-64/deploying/deploying/command-line-start-and-stop.html)


Useful links:
* [Adobe documentation](https://docs.adobe.com/content/help/en/experience-manager-64/deploying/introduction/technical-requirements.html)