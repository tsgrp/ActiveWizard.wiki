Active Wizard Form Templates (Page Set Instances) can be linked to an Adobe form template where the answers from the wizard form are used to generate a PDF rendition based on the Adobe form template.

OpenContent decides to use an Adobe form template for the Active Wizard form template by convention.  If there is a `<PSI name>-template.pdf` in templates folder on the classpath (see below), it will use this form to generate the PDF rendition.  Otherwise, the default FTL will be used as normal.  **NOTE:** it is also by convention that the Adobe form be named using all lowercase and replacing spaces with underscores.  For example, if your Active Wizard form template is "Simple CR", the adobe form template should be named `simple_cr-template.pdf`.

It's important to make sure that the fields on both forms match, based on the input type.  For text inputs and single select dropdowns, the Adobe Form's field must match the PSI's question "short-label".  

**TODO - Graham edits here after updates**
Checkboxes in Adobe Forms work a bit differently.  Each individual checkbox is essentially its own "field", and it's assumed that a value of "Yes" for that field will make it checked on the final form.  So, when configuring Wizard forms, if you want to use checkboxes, the _answer value_ on the PSI needs to match the _checkbox field_ on the Adobe Form.

### Template Classpath Location
The classpath location for templates depends on your back end ECM system:

ECM System | Template Classpath Location
--- | ---
Documentum or Hbase | `${oc.deploy}/WEB-INF/classes`
Alfresco | `${alfresco.webapp}/WEB-INF/classes/alfresco/module/com.tsgrp.opencontent/templates/`

