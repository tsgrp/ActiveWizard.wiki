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
- https://github.com/tsgrp/HPI/wiki/Building-And-Deploying-HPI-2.x-From-Source

Note that for client installations, HPI is almost always built and deployed as a WAR file.

## Active Wizard Admin

### Properties Files
Default properties are located in: `build.properties` and `build-filter.properties`.  Any property located in either of these files can be overridden in a `build-comp` or `build-over` properties file.  Properties work like this:

- Properties in a `build-over` take highest priority
- Properties in a `build-comp` take second priority
- Properties not in either of the above default to their value in `build.properties` or `build-filter.properties`

The `build-comp` should contain properties that are specific to the machine that is _building_. The `build-over` should contain overlay information.  In this way, you can build multiple environments on the same machine.

### Setting up the source to build
To set up the source for building:

1. Create or modify your build-comp-${computer-name}.properties file
  - See `build-comp-CALLISTO.properties` as an example
  - Important properties to override:
    - `OC_REST_URL` - defaults to `/OpenContent/rest`, the REST service root URL.  You must override this if your OC WAR is not deployed to the same tomcat as AW admin.  This is likely the case if your running on Alfresco.  If you're deploying WizardAdmin and OpenContent to the same application server, you do not need to override this property.
    - `tomcat.home` - your Tomcat home _on the build machine_.  This is needed so the compiler can pull in the appropriate jars for a build.  **This is NOT the home of the eventual deployment location**.  For that, see `webapp.home`.  If you're not deploying to Tomcat, then this should be your application server root folder, and you'll probably need to tweak other properties as well to get the build to pick up the correct jars.
    - `webapp.home` - the location on the machine where the WizardAdmin webapp folder will be located.  Typically, this is `${tomcat.home}/webapps/WizardAdmin`, which is the default value.  If you're building and deploying to the same machine using Tomcat, you don't need to override this property.
    - `DOCBASE` - for Documentum environments, this is the docbase that AW Admin will try to connect to.  The default is set to TSG's internal default AW docbase, currently `hpi_dev_71`.
1. Create or modify a build-over-${overlay-name}.properties file (Optional).
  - This is typically for overriding any non-build related properties or environment specific properties
  - Common properties to override:
    - `webapp.home` - make sure that the webapp.home is the location where the WizardAdmin folder will be located on the target environment
    - All properties in `build-over-ALFRESCO`. It's currently impossible to specify two `build-over` files during the build.  So, for an alfresco environment with a build over, you'll want to do this:
      - Copy all properties from `build-over-ALFRESCO` to your overlay.
      - Add any additional properties you need to tweak for the environment. 

### Building AW Admin

Use the following steps to build the Active Wizard admin:

1. Open a command prompt to your AW source directory.
1.  Build using Ant:
  - Typical build: `ant buildAll,deploy` - build AW Admin and deploy to this machine
  - Other builds:
    - `ant buildAll,deploy -Doverlay=ALFRESCO` - apply an overlay using the -Doverlay switch
    - `ant buildAll,war` - build a Wizard.war file rather than deploying (If you are using this command, you might want to override the `build-extra` property on your `build-comp-${computer-name}.properties` file to specify the location where the war would be added)
    - `ant buildAll,deploy -DDEV=t` - The DEV=t switch tells the build to *not* clean the build dir prior to building.  This should only be used for development purposes.