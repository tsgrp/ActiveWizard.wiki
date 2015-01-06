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

## Republish HTML5 Form Templates

## Resave HTML5 Form Workflow Rules