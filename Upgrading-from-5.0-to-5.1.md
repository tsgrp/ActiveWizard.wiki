## Use HTML5 or Flex?
When running Active Wizard 5.1, the Adobe Flex version of Active Form is still available for use.  By default, all forms use the HTML5 version of Active Form.  However, some Active Wizard features may not be available in the HTML5 version.  For a current list of the features that need to be added to HTML5 Active Form [see here](https://github.com/tsgrp/ActiveWizard/issues?q=is%3Aopen+is%3Aissue+label%3AHTML5+label%3Aenhancement).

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

## Re-save HTML5 Form Workflow Rules
Any form that uses HTML5 and has workflow rules must have the roles re-saved. This will allow the application to create a JSON rendition of each role object.  

1. Login to the AW Admin as a wizard administrator.
1. For each form that has workflow rules and will be used in the HTML5 Active Form:
  - Edit each role for the form
  - No changes are necessary.  Simply save the role so that the application can create a JSON rendition of the role.

## Alfresco Specific Steps

### Archive Form Templates with Workflow Rules and Re-Create After Upgrade
Any form that uses HTML5 must be archived before the upgrade and recreated after the upgrade. This will allow the application to apply the correct aspects and to create JSON renditions of the page set definition object and the workflow rules.  

1. Prior to the upgrade, archive any Form Template that will be used in the HTML5 Active Form using the Page Set Archiver.  After archiving, delete the Form Template and the form template's workflow rules.
1. Execute the upgrade
1. After the upgrade, upload the archived forms to the repository using the Page Set Archiver. Make sure to also upload the form's workflow rules.
1. Login to the AW Admin as a wizard administrator.
1. Publish each uploaded form from above:
  - Manage the Form Template
  - Publish a new version of the template
  - Make the new version active


## Documentum Specific Steps

### Republish HTML5 Form Templates
Any form that uses HTML5 must have it's template republished.  This will allow the application to create a JSON rendition of the page set definition object.  

1. Login to the AW Admin as a wizard administrator.
1. For each form that will be used in the HTML5 Active Form:
  - Manage the Form Template
  - Publish a new version of the template
  - Make the new version active

