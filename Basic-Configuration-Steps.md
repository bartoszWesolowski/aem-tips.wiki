AEM has all configurations needed to run OOTB right away but there are many options to customize the instance. Here you could find a list of selected services that might need some attention when setting up the instances. Full list available with [Adobe documentation](https://docs.adobe.com/content/help/en/experience-manager-64/deploying/configuring/configuring.html#primary-configuration-considerations)

# Primary Configuration Considerations
Primary areas that are commonly configured for most starting projects. 

## Classic/Touch UI choice
AEM comes with two UI options and can be configured to use one of them by default. This can be done with **Day CQ Root Mapping**. 

## Version Purging 
In a standard installation AEM creates a new version of a page or node whenever you activate a page (after updating the content).You can also create additional versions on request using the Versioning tab of the sidekick. All these versions are stored in the repository and can be restored if required.
These versions are never purged, so the repository size will grow over time and therefore need to be managed.

## Single sign on
Single Sign On (SSO) allows a user to access multiple systems after providing authentication credentials (such as a user name and password) once. A separate system (known as the trusted authenticator) performs the authentication and provides Experience Manager with the user credentials. Experience Manager checks and enforces the access permissions for the user (i.e. determines which resources the user is allowed to access).
