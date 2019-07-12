Some clients want to be able to launch directly into the form and show a confirmation page upon form completion.  This page describes how to set this up.

## OCMS Admin Config
First, go into the OCMS admin in the `Workflow -> Active Wizard Forms` section.  Follow these steps:

- Add your form template to the list of forms configured
- Set an action to perform upon completion if desired.  Setting this to start the approval route is common.
- Change the slider to enable streamline mode for the form and configure related settings below.

## Launch a form in Streamline Mode
Forms can be launched in streamline mode by formatting the URL as:

`<server>/ocms/activeform/<form-name>/streamline/new`

For example:
`http://edge1.tsgrp.com/ocms/activeform/Simple Workflow CR/streamline/new`