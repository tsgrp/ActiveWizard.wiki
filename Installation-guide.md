The open source offering of the Active Wizard product is a combination of multiple TSG products, all of which are required for the Active Wizard to be fully functional. These products include: HPI, OpenContent, Active Wizard Admin, and OpenAnnotate (optional but recommended for PDF annotation purposes).  The installation process differs between the two supported ECM platforms, so this guide includes sections to handle the differences in deployment for Alfresco and Documentum.  Note that there are repository agnostic steps after the repository specific steps.

The Active Wizard Document Compliance solution is not offered as a part of the Active Wizard's open source offering. [Contact us](http://www.tsgrp.com/about/contact.jsp) for more details.

## Documentum ##
### Composer Projects ###
Install the following Composer Projects in order: 

1. Active Wizard
1. Active Wizard Controlled Doc Solution (Optional)
1. Active Wizard Adobe Connector (Optional)

### Jobs ###
Verify the timing of tsg_promote_effective job (optional - only if using Controlled Doc Solution).  By default, Composer sets the job to run every day at the time that the DAR was deployed.  This is not likely what you want.  TSG's suggestion is to have the job run run every night during the middle of the night (ex: 2AM).  

Also, by default Composer will set the Job to stop running after one year.  If not changed, this will cause issues.  The end date must be set to something, so TSG suggests setting the date to something far in the future.

### Folder Security ###
If possible, set up the repository to use Folder Security.  This can be accomplished in DA with the following steps:

1. Login to DA as an administrator (ex: dmadmin)
1. Navigate to Administration -> Basic Configuration -> Content Servers
1. Right click on the content server and choose properties
1. Under 'Authorization Settings' change the 'Inherit Permission Set From' value to 'Folder'
1. Click OK to save.

Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.

If `User` or `Type` security is required, the `aw_doc` TBO will handle security for Active Wizard objects.  However, there will be a small performance hit on every `aw_doc` save.  

### Lifecycle Actions ###
In order for ACL application to work properly when Forms and Controlled Documents enter various lifecycle states, the repository must be set up to run these actions as a superuser.  This can be accomplished in DA with the following steps:

1. Login to DA as an administrator (ex: dmadmin)
1. Navigate to Administration -> Basic Configuration -> Repository
1. Right click on the repository and choose properties
1. Under 'Authorization Settings' change the 'Run Actions As' value to 'Superuser'
1. Click OK to save.

Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.

If any other setting is required for your repository, the various ACLs used by Active Wizard will likely need modifications to allow lifecycle actions to run properly.

### Users and Groups ###
Add users and / or groups to the following:

1. wizard_administrators
1. wizard_contributors
1. wizard_doc_editors
  * Note, as of 4/2015, all wizard_doc_editors also need to be wizard_contributors.  [See here for more information.](https://github.com/tsgrp/ActiveWizard/issues/50)

### Audit Trail Indexing ###
The View Audit History action in HPI can be very slow depending on the size of the audit table.  To speed up the action, add an index to the `chronicle_id` field in the `dm_audittrail` table:

```SQL
EXECUTE make_index WITH type_name='dm_audittrail', attribute='chronicle_id'
```

## Alfresco ##

Alfresco Prerequisites:
- Alfresco One 4.2.1+ (previous versions can be supported but may require a customized build process)
- Alfresco administrator user credentials
- Ensure Alfresco Tomcat is shut down.

### AMP Installation ###
1. Retrieve Wizard-compatible OpenContent AMP (TODO: link to be provided in future on Open Source offerings page) or build AMP using the wizardAlfresco TSG product. For more information on building OpenContent see [here](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem).
1. Follow OpenContent AMP installation instructions (TODO: add OpenContent Wizard AMP to the Wizard Downloads in the Open Source downloads section). For more information on installing OpenContent see [here](https://github.com/tsgrp/OpenContent/wiki/Installation-guide).
1. Start Alfresco, verify that the Alfresco Explorer web application can be logged into

### Repository Setup ###
1. Run the wizardSetup webscript. This script will create necessary folders and groups for the Wizard. Note - the AW Getting Started.ACP should handle this for OS downloads.  Steps:
  1. Navigate to `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/service/wizard/awSetup` in a browser (NOTE: in Alfresco 5, the address is: `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/s/wizard/awSetup`)
  1. Supply superuser credentials when asked for login information.
1. Verify that the following groups have been created:
  * wizard_administrators
  * wizard_contributors
  * wizard_doc_editors
1. Verify/set the permissions of the Wizard folders: 
   * admin
     * (do not inherit permissions)
     * (wizard_administrators) - coordinator
     * (wizard_contributors) - consumer
   * autonumber
     * (do not inherit permissions)
     * (wizard_administrators) - collaborator
     * (wizard_contributors) - editor
   * production
     * (do not inherit permissions)
     * (wizard_administrators) - coordinator
     * (wizard_contributors) - consumer
   * query
     * (do not inherit permissions)
     * (wizard_administrators) - coordinator
     * (wizard_contributors) - consumer
   * scripts (see note below - a separate ACP creates this folder)
     * (do not inherit permissions)
     * (no permissions)
   * wizard
     * (do not inherit permissions)
     * (wizard_administrators) - collaborator
     * (wizard_contributors) - collaborator
   * workflow
     * (do not inherit permissions)
     * (wizard_administrators) - coordinator
     * (wizard_contributors) - consumer

   * Note: to import the scripts folder and create scripts contents: 
     * Alfresco 4.x: Go to http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco
       - Navigate to Company Home on the left hand side 
       - Inside Company Home/Wizard, click on 'more actions' and 'import' AWScripts.acp
     * Alfresco 5.x: Ensure the `share-import-export` add-on is installed
       - Go to Admin Tools -> Import
       - Import the `AWScripts.acp` to the `Company Home/Wizard` folder
     * Location of AWScripts.acp: (HPI Trunk)\setup-aw\alfresco\4.2 (or 5.0)\scripts\AWScripts.acp
     * If you are running Alfresco 5.0+, Alfresco Explorer no longer exists
        * Go to https://addons.alfresco.com/addons/importexport-acpzip-share and grab the share-import-export-0.1-JAR-alfresco-4.zip (will work with 5, even though it is noted for Aflresco 4)
        * Dump the share-import-export-v0.1.jar into tomcat/shared/lib
        * Restart Alfresco and navigate to Admin Tools --> Import in Share
        * After importing the AWScripts.acp, the scripts folder and makeDocsEffective.js file are created

## AW Admin Install ##

1. Deploy the Active Wizard Admin web application
  1. Deployment options for Alfresco environments: 
    - For ease and speed of deployment, deploy to the Alfresco Tomcat. If you choose this option, shut down the Alfresco Tomcat server before deployment.
    - Alternatively, for better performance and reduction of server load, deploy to an alternative Tomcat or Java web server. This is what TSG recommends for production deployments.
  1. Steps to deploy:
    1. Download the Active Wizard Admin or obtain the WAR from TSG
       1. Drop the Wizard WAR in the Tomcat webapps folder.
       1. Expand the WAR (either unzip to /Wizard)
    1. Alternatively, build the Active Wizard Admin (More info in [the build guide](https://github.com/tsgrp/ActiveWizard/wiki/Build-Guide))
       1. Check out the AW trunk
       1. make a setenv-[computer_name].bat and a build-comp-[computer_name].properties
       1. Open a command prompt where the setenv file is located, then run **setenv-[computer_name].bat**
       1. Run **ant buildAll deploy -Doverlay=ALFRESCO** (a Wizard folder will be created in your Alfresco tomcat /webapps) (For more information see [the build guide](https://github.com/tsgrp/ActiveWizard/wiki/Build-Guide))
       1. If necessary, edit the AbtServer.properties file located in /Wizard/WEB-INF/classes such that the OC_REST_URL and OC_BASE_URL properties contain your local OC URL Below is an annotated example
       1. Restart Tomcat

**Wizard Admin Connection to OC (Alfresco Example)**
```Properties
#SOAP bindings (no longer used as of AW 5.1)
OC_BASE_URL=http://myserver:8080/alfresco/cmis/OpenContent/services/
#REST bindings
OC_REST_URL=http://myserver:8080/alfresco/OpenContent
```

**Wizard Admin Connection to OC (Non-Alfresco Example - Deployed to same Tomcat as OC)**
```Properties
#SOAP bindings (no longer used as of AW 5.1)
OC_BASE_URL=/OpenContent/services/
#REST bindings
OC_REST_URL=/OpenContent/rest
```

**Wizard Admin Connection to OC (Non-Alfresco Example - Deployed to Different Tomcat as OC)**
```Properties
#SOAP bindings (no longer used as of AW 5.1)
OC_BASE_URL=http://myserver:8080/OpenContent/services/
#REST bindings
OC_REST_URL=http://myserver:8080/OpenContent/rest
```

## Create Form Templates ##
In order to create forms in HPI, one or more Form Templates must exist in the system.  You can either create form templates from scratch in the WizardAdmin application, or if you have an archive file (.psa), you can use the Page Set Archiver (PSA) tool to deploy them.  Steps if using the PSA tool:
 
1. Go to ${HPI home}/HPI\setup-aw\page-set-archiver\dist and extract page-set-archiver-5.0.zip in a local folder (not inside HPI).
  1. Open psa.properties and modify/make sure oc.rest.root=http://localhost:8080/alfresco/OpenContent
  1. Move the file "Simple CR.psa" from setup-aw\sample-page-sets\alfresco to your local page-set-archiver folder
  1. Open a command prompt from this folder
  1. run **psa.bat**
    1. When prompted for a repository name, hit enter. This option is not needed for Alfresco repositories	
    1. When prompted for a user id, enter the user name of a user that has been added to the wizard administrators group
    1. When prompted for a password, enter the password for the user	
    1. When prompted for what to do, type upload
    1. When prompted for a Page Set Archive file, type Simple CR.psa
    1. When prompted for confirmation, type y	
    1. When prompted to upload workflow rules, type y	
    1. Verify that an “UPLOAD COMPLETE” message is displayed
  1. After Upload you should have the following:
    * a Simple CR folder in  Wizard/admin with 8 files inside
    * a file in  Wizard/query
    * 4 files in  Wizard/workflow
1. Configure Form Instance Autonumbering (optional)
  * Follow the steps above, but choose 'autonumber' as the action to perform.
  * The PSA tool will walk you through setting up an autonumber configuration for your form.

## Publish and Activate Form Template(s) ##
1. From a web browser navigate to http://${tomcat-server}:${tomcat-port}/WizardAdmin
1. Log in as a Wizard Administrator
1. Click **Manage Form Template**
1. Select a Form Template and click **continue**
1. Click the **publish** button
1. Enter a comment and click the **publish** button
1. When publish is complete, click the **manage versions** button
1. Select the 1.0 version that was just published and click the **make active** button.  
  * Alfresco Note - because of Alfresco's "eventual consistency" issue, the published version may not appear until 30-60 seconds after the publish completes.
1. Click the **Logout** link the upper right corner of the screen

Once the above process is complete, wizard contributor users should be able to create form instances in HPI using the Create Wizard Form action.