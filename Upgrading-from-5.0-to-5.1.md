## Use HTML5 or Flex?
When running Active Wizard 5.1, the Adobe Flex version of Active Form is still available for use for most supported ECM repositories.  Alfresco 5 is the lone exception where Flex is no longer available since our SOAP services are no longer supported in Alfresco 5.  

By default, all forms in Active Wizard 5.1 use the HTML5 version of Active Form.  However, some Active Wizard features may not be available in the HTML5 version.  For a current list of the features that need to be added to HTML5 Active Form [see here](https://github.com/tsgrp/ActiveWizard/issues?q=is%3Aopen+is%3Aissue+label%3AHTML5+label%3Aenhancement).

If you would like a particular form to use the Flex Active Form, simply put the following JSON into your `config-project.js` in HPI:

```javascript
var wizardLegacyConfig = {
  legacyPageSets: [
    "My Flex Form 1",
    "My Flex Form 2"
  ]
};
var config = {
    //omitted other config JSON here - the important part for legacy forms is:
    "createwizardform" : wizardLegacyConfig,
    "resumeform": wizardLegacyConfig
};
```

Note that the Flex module will only work if the SOAP endpoints of OC are deployed.  By default, OC only deploys the REST endpoints.  More than likely, additional project time will be needed in order to get Flex working properly.  TSG recommends upgrading to the HTML5 Active Form.  

Additionally, Alfresco 5 does not support the SOAP endpoints, so clients on Alfresco 5 and above must use the HTML5 version.

### Archive Form Templates with Workflow Rules and Re-Create After Upgrade
All forms must be archived before the upgrade and recreated after the upgrade. This will allow the application to apply the correct aspects (Alfresco) and to create JSON renditions of the page set definition object and the workflow rules.  

Additionally, starting with Active Wiard 5.1, the Form Template's `instance_type` attribute is now an OC Bean name rather than a repository specific string.  Any "Set Property" rules in the form similarly use the OC Bean Name rather than repository specific naming.  This change allows Page Set Archive files (PSAs) to be repository agnostic, provided no repository specific passthrough queries are used.

1. Prior to the upgrade, archive all Form Templates.  
1. After archiving, delete each Form Template.  This process should also delete the form template's workflow rules.
1.  Delete all Query objects using the AW Admin.
1. Execute the upgrade
1. After the upgrade, upload the archived forms to the repository using the Page Set Archiver. Make sure to also upload the form's workflow rules.
1. Login to the AW Admin as a wizard administrator.
1. For each uploaded form from above:
  - Manage the Form Template
  - Checkout the Form Template
  - Change the instance type to the correct type.  If you are not sure, use `Page Set Instance`.
  - Checkin the Form template
  - If any pages use a "Set Property" rule, edit the page and modify the rule to ensure that the correct property is configured.  Save the page.
  - Publish a new version of the Form Template
  - Make the new version active

## Alfresco Specific Steps
When redeploying the new OpenContent AMP, be sure to clear out the model cache from the Solr archive-SpacesStore and workspace-SpacesStore folders.

If, while deleting Page Set Definitions in the admin, you run into an error saying something like:

```
java.lang.IllegalStateException: Source node class has no callback: {http://www.tsgrp.com/model/tsg/1.0}doNotAutoRender
```

This is due to Alfresco expecting that `doNotAutoRender` aspect to be on the node, but it is not.  The workaround is to delete the object(s) directly from Share.

## Documentum Specific Steps
None
