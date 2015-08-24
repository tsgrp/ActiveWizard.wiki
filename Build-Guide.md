This page will describe how to build the various components of the Active Wizard from the source

## Build requirements
- Gradle 1.x (latest version)
- Ant 1.8.x or above

## Active Wizard Source Code
See [this page in the TSG Wiki](http://wiki.tsgrp.com/index.php/Active_Wizard#SVN) for source code information.

## OpenContent
OpenContent is required for communication with the underlying repository.  As of Active Wizard 5.0, both the SOAP and REST endpoints are required.  Once ActiveForm moves to HTML5, only the REST endpoints will be needed.

OpenContent must be built with the relevant Active Wizard modules included.  See the `wizardAlfresco` and `wizardDctm` projects as examples.

See the following pages for more instructions on how to build OpenContent:
- https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent
- https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem

## HPI
Use the `wizard-alfresco` and `wizard-dctm` HPI projects as examples on how to build HPI for Active Wizard.

For more information on how to build HPI, see
- https://github.com/tsgrp/hpi/wiki/Building-and-deploying-hpi-2.x 

Note that for client installations, HPI is almost always built and deployed as a WAR file.

## Active Wizard Admin
Use the following steps to build the Active Wizard admin:

1. Create or modify your build-comp-${computer-name}.properties file
  - See `build-comp-CALLISTO.properties` as an example
  - Important properties to override:
    - `OC_BASE_URL` and `OC_REST_URL` - these are needed if your OC WAR is not deployed to the same tomcat as AW admin.  This is likely the case if your running on Alfresco.  `OC_BASE_URL` is the root URL for SOAP services.  `OC_REST_URL` is the REST service root URL.
    - `tomcat.home` - your Tomcat home.  If you're not deploying to Tomcat, then this should be your application server root folder
    - `webapp.home` - the location on the machine where the WizardAdmin folder will be deployed.  Typically, this is `${tomcat.home}/webapps/WizardAdmin`
      - NOTE: If you are building for a client make sure that the webapp.home is the location where the WizardAdmin folder will be located on the client's machine.
1. Create or modify a buld-over-${overlay-name}.properties file
  - This is typically for overriding any non-build related properties
1.  Build using Ant:
  - Typical build: `ant buildAll,deploy`
  - Other builds:
    - `ant buildAll,deploy -Doverlay=ALFRESCO` - apply an overlay using the -Doverlay switch
    - `ant buildAll,war` - build a Wizard.war file rather than deploying
    - `ant buildAll,deploy -DDEV=t` - The DEV=t switch tells the build to *not* clean the build dir prior to building.  This should only be used for development purposes

## Active Form (Flex Module)
To build Active Form, you must have Adobe Flex Builder installed.  You can get it from the TSG Snap Server.

TODO - detail out instructions here.  But, remember that this will go away when we move away to Flash to HTML5