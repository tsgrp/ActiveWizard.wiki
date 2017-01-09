Wizard Forms (Page Set Instances) can be linked to Adobe Forms where the answers from the PSI are mapped to the potential inputs in the Adobe Form.

By convention, if there is a `<PSI name>-template.pdf` in templates folder, it will be assumed that this is an Adobe Form mapping to the PSI of the same name.  Otherwise, the default FTL will be used as normal.  **NOTE:** it is also by convention to name these using all lowercase and replacing spaces with underscores.  For example, "Simple CR" would map to a "simple_cr-template.pdf".

It's important to make sure that the fields on both forms match, based on the input type.  For text inputs, single select dropdowns, and radio buttons, the Adobe Form's field must match the PSI's question "short-label".  

Checkboxes in Adobe Forms work a bit differently.  Each individual checkbox is essentially its own "field", and it's assumed that a value of "Yes" for that field will make it checked on the final form.  So, when configuring Wizard forms, if you want to use checkboxes, the _answer value_ on the PSI needs to match the _checkbox field_ on the Adobe Form.

### Template Location

OpenContent on Documentum or Hbase - `${oc.deploy}/WEB-INF/classes`

OpenContent on Alfresco - `${alfresco.webapp}/WEB-INF/classes/alfresco/module/com.tsgrp.opencontent/templates/`

