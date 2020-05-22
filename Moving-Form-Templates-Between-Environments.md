Active Wizard form templates can be migrated between environments using the Page Set Archiver tool.  This is a command line application that utilizes OpenContent services to archive and upload form templates.

## Installation
Before beginning installation, be sure that the installation machine has a Java 1.7+ installation as well as the ability to call the desired OpenContent service endpoints for each environment (archive and upload).

1. Extract the `page-set-archiver-5.0.zip` file to your directory of choice
1. Edit the `psa.properties` file.  Set the `oc.rest.root` property to:
  - `http://<oc-server>/OpenContent/rest` (for non-Alfresco OC)
  - `http://<oc-server>/alfresco/OpenContent` (for Alfresco OC)

## User Guide
Once the Page Set Archiver is configured, start the PSA tool by simply navigating to the directory the zip was extracted to, opening a shell/command prompt and executing the `psa` bat or shell script.

Follow the prompts to log in to the ECM repository.  Once you are logged in, a number of options are available: `archive, archiveAll, archiveActive, upload, uploadAll, publishAll, or autoNumber`.  These options are detailed below.

### archive
Use this option to archive a single Page Set Definition into a `.psa` file.  Using this option gives you the ability to include or exclude workflow rules from the archive file.

### archiveAll
Use this option to archive _all_ Page Set Definitions in the respository.  When using this option, all forms are archived, and all workflow rules are included in the archive files.  Note - this option is experimental and may not perform correctly.

### archiveActive
This option is the same as `archiveAll`, except that only active forms are archived.  Note - this option is experimental and may not perform correctly.

### upload
Use this option to upload a single `.psa` file to the repository.  When using this option, the uploaded Page Set Definition in the `.psa` file must not already exist in the target repository.  If it does, the PSA tool will not allow the `.psa` file to upload.  In this case, you can either:

1. Delete the form template using the WizardAdmin application.
1. Manually delete the following objects and folders (in this order):
    - If the form template uses workflow rules, delete all of the form template's `<role-name>_Role.xml` in `/Wizard/workflow`
    - If the form template uses workflow rules, delete the `<form-name>_Activities.xml` in `/Wizard/workflow`
    - Delete the form template's admin folder contained here: `/Wizard/admin/<form-name>`
    - Delete the form template's production folder contained here: `/Wizard/production/<form-name>`
1. Utilize the PSA tool to upload the new form template.
1. Publish and Activate the Form template.  This can be done through the WizardAdmin or PSA tool.

### uploadAll
Use this option to upload all `.psa` files in a directory to the target repository.  Similar restrictions apply using this option as with `upload`.  Note - this option is experimental and may not perform correctly.

### publishAll
Use this option to automatically publish all forms in the repository that are not already published.  Forms can also be optionally activated as well.  Note that if a form in the repository is already published, it is skipped.

### autoNumber
Use this option to setup a form instance auto number.  Note that the PSA tool only supports initializing a new autonumber.  Editing an existing autonumber can be done by manipulating the objects in the repository under `/Wizard/autonumber`

Form instance autonumbers have the following format: `${prefix}${nextNumber}${suffix}`.  Both the `prefix` and the `suffix` parameters are optional.  `nextNumber` is required.  For example, if I would like my form numbering to look like this: `ABC-###-XYZ`, I would enter `ABC-` as the prefix, `-XYZ` as the suffix and `001` as the next number (or whatever number I want the next form to be set to.

Note that zero padded numbers are allowed and numbers may overflow the padding.  In the example above, once form `ABC-999-XYZ` is created, the next form number will be `ABC-1000-XYZ`.
