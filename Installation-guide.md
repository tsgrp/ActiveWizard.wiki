TODO - revamp this (these are just quick notes)

1. Documentum - Install Composer Projects: Active Wizard, Active Wizard Controlled Doc Solution (Optional), Active Wizard Adobe Connector (Optional)
1. Alfresco - Install AMP and restart Alfresco.  Install the Wizard ACP.
1. Documentum only - ensure that application/json dm_format exists.  If not, create it.  Both 'name' and mime_type should be set to 'application/json'
1. Documentum Only - Install jar files to JMS.  Restart JMS (optional - only if using compliance solution)  Jar files: Wizard-dctm-methods-5.0.jar, tsgrp-1.5.jar, tsgrp-dctm-1.5.jar
    - **NOTE** - check into this.  May not be needed anymore, given modules in latest composer projects.
1. Documentum Only - Verify timing of tsg_promote_effective job (optional - only if using compliance solution).  Suggested - set to run once in the middle of the night.  Bump out end date (defaults to one year)
1. Documentum Only - If possible, set Folder security.  If not, aw_doc TBO will handle it (small performance hit on every aw_doc save).  Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.
1. Documentum Only - Set lifecycle run actions as setting to "superuser".  Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.
1. Install applications: hpi, OpenContent, WizardAdmin, OA (Optional)
1. Add users to Groups