TODO - revamp this (these are just quick notes)

1. Documentum - Install Composer Projects: Active Wizard, Active Wizard Controlled Doc Solution (Optional), Active Wizard Adobe Connector (Optional)
1. Alfresco - Install AMP and restart Alfresco.  Install the Wizard ACP.
  * Notes - need to install AMP anymore or does OC auto deploy it?  What about editing the web.xml for the rest servlet?  Is that still needed?
1. Documentum only - ensure that application/json dm_format exists.  If not, create it.  Both 'name' and mime_type should be set to 'application/json'
1. Documentum Only - Verify timing of tsg_promote_effective job (optional - only if using compliance solution).  Suggested - set to run once in the middle of the night.  Bump out end date (defaults to one year)
1. Documentum Only - If possible, set Folder security.  If not, aw_doc TBO will handle it (small performance hit on every aw_doc save).  Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.
1. Documentum Only - Set lifecycle run actions as setting to "superuser".  Note, if this setting is changed, the docbase must be restarted prior to using Active Wizard.
1. Install applications: hpi, OpenContent, WizardAdmin, OA (Optional)
1. Add users to Groups
1. Documentum Only - Add an index to the `chronicle_id` field in the `dm_audittrail` table.  Without doing this, the View Audit History action can be very slow depending on the size of the audit trail table.
  * DQL to add this index: `EXECUTE make_index WITH type_name='dm_audittrail', attribute='chronicle_id'`

**AW Admin Install**

1. Ensure Tomcat (or other app server) has Tag Pooling *disabled*