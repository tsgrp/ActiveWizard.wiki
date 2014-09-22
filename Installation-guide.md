# This guide is a work in progress. 

TODO - revamp this (these are just quick notes)

1. Documentum - Install Composer Projects: Active Wizard, Active Wizard Controlled Doc Solution (Optional), Active Wizard Adobe Connector (Optional)
1. Alfresco - Install AMP and restart Alfresco.  Install the Wizard ACP.
  * Notes - need to install AMP anymore or does OC auto deploy it?  What about editing the web.xml for the rest servlet?  Is that still needed?
1. Documentum Only - Verify timing of tsg_promote_effective job (optional - only if using compliance solution).  Suggested - set to run once in the middle of the night.  Bump out end date (defaults to one year)
1. Documentum Only - If possible, set Folder security.  If not, aw_doc TBO will handle it (small performance hit on every aw_doc save).  Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.
1. Documentum Only - Set lifecycle run actions as setting to "superuser".  Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.
1. Install applications: hpi, OpenContent, WizardAdmin, OA (Optional)
1. Add users to Groups
1. Documentum Only - Add an index to the `chronicle_id` field in the `dm_audittrail` table.  Without doing this, the View Audit History action can be very slow depending on the size of the audit trail table.
  * DQL to add this index: `EXECUTE make_index WITH type_name='dm_audittrail', attribute='chronicle_id'`

**AW Admin Install**

The open source offering of the Active Wizard product is a combination of multiple TSG products, all of which are required for the Active Wizard to be fully functional. These products include: HPI, OpenContent, Active Wizard Admin, and OpenAnnotate (optional but recommended for PDF annotation purposes).  The installation process differs between the two supported ECM platforms, so this guide will be broken up into discrete Alfresco and Documentum sections.

Note that the Active Wizard Document Compliance solution is not offered as a part of the Active Wizard's open source offering. [Contact us](http://www.tsgrp.com/about/contact.jsp) for more details.

## Alfresco ##

Alfresco Prerequisites:
- Alfresco One 4.2.1+ (previous versions can be supported but may require a customized build process)
- Alfresco administrator user credentials

Alfresco steps:
- Ensure Alfresco Tomcat is shut down.
- Retrieve Wizard-compatible OpenContent AMP (TODO: link to be provided in future on Open Source offerings page) or build AMP using the wizardAlfresco TSG product. For more information on building OpenContent see [here](https://github.com/tsgrp/OpenContent/wiki/Building-OpenContent-as-an-Alfresco-Subsystem).
- Follow OpenContent AMP installation instructions (TODO: add OpenContent Wizard AMP to the Wizard Downloads in the Open Source downloads section). For more information on installing OpenContent see [here](https://github.com/tsgrp/OpenContent/wiki/Installation-guide).
- Start Alfresco, verify that the Alfresco Explorer web application can be logged into
- Run the wizardSetup webscript. This script will create necessary folders and groups for the Wizard. Note - the AW Getting Started.ACP should handle this for OS downloads.  Steps:
  - Navigate to `http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco/service/wizard/awSetup` in a browser
  - Supply superuser credentials when asked for login information.
- Verify that the following groups have been created:
  - wizard_administrators
    - Can cancel workflows, reassign workflow tasks, view forms, view audit trails, and view workflow status.
  - wizard_contributors
    - Can create forms, start review and approval workflows, complete workflow tasks, delegate workflow tasks, view workflow status, and view audit trails.
  - wizard_doc_editors
    - (TODO describe the role of doc editors)
- Verify/set the permissions of the Wizard folders: 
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
   * scripts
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

   * Note: to import the scripts folder and have makeDocsEffective.js created as the content: 
     * Go to http://${alf-tomcat-server}:${alf-tomcat-port}/alfresco 
     * Navigate to Company Home on the left hand side 
     * Inside Company Home/Wizard, click on 'more actions' and 'import' AWScripts.acp

(TODO add the permissions here)
- Install the AWScripts.acp into the /Wizard folder.  This will create /Wizard/scripts/makeDocsEffective.js.  Note - the AW Getting Started.ACP should handle this for OS downloads.
- Upload PSA via Page Set Archiver (TODO add steps)
- Activate PSA via Wizard Admin (TODO add steps)
- Deploy the Active Wizard Admin web application
  - Two recommended deployment options: 
    - For ease and speed of deployment, deploy to the Alfresco Tomcat. If you choose this option, shut down the Alfresco Tomcat server before deployment.
    - Alternatively, for better performance and reduction of server load, deploy to an alternative Tomcat or Java web server. This is what TSG recommends for production deployments.
  - Steps to deploy:
    - Download the Active Wizard Admin for Alfresco (TODO include in OS download AW bundle)
    - Alternatively, build the Active Wizard Admin (TODO include build guide link) 
    - Drop the Wizard WAR in the Tomcat webapps folder.
    - Expand the WAR (either unzip to /Wizard)
    - If necessary, edit the AbtServer.properties file located in /Wizard/WEB-INF/classes such that the OC_REST_URL and OC_BASE_URL properties contain your local Alfresco's URL (default is http://localhost:8080/alfresco)

## Documentum ##