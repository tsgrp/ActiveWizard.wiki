In the TSG controlled documents solution, documents are Approved by the active wizard workflow.  After the document is Approved, the typical use case goes like this:

1. While the document is Approved, a user (out of the box, needs to be a wizard_administrator) can set the document's Effective Date.  This date is sometime in the future to allow for a training window on the new document.
1. Every night a job runs to look for documents that need to be made effective.  If a document is found, the job promotes the x.0 Approved document to x.0 Effective.  Version x-1 is moved to the Superseded lifecycle state.

While the above process works well for client environments, it can be cumbersome for Development and demos.  Use the steps below to streamline the process.  

Note that the processes described on this page also apply to other jobs:

* Make Docs Obsolete (Alfresco only as of 12/2014)
* Trigger Periodic Review (Alfresco only as of 12/2014)

## Generic
No matter what the backend repository is, to get this to work, you must set the Effective Date or Obsolete Date  to today's date.

For each of the three jobs (Make Docs Effective, Make Docs Obsolete and Trigger Periodic Review) there are endpoints that exist in OCMS. All a user needs to do is hit the endpoint and it will trigger the job. See below for the endpoints (all are POST):
1. Make Docs Effective - http://localhost:8080/OpenContent/rest/aw-job/makeDocsEffective
1. Make Docs Obsolete - http://localhost:8080/OpenContent/rest/aw-job/makeDocsObsolete
1. Trigger Periodic Review - http://localhost:8080/OpenContent/rest/aw-job/startPeriodicReviewWorkflow

## Alfresco
1. Connect to Alfresco via a JMX console such as jConsole.exe
  - See [here](https://github.com/tsgrp/OpenContent/wiki/Installation-guide#ensure-alfresco-is-accessible-via-jmx) for links to Alfresco documentation for connecting via JMX.
1. Under the MBeans tab, navigate to: 
  * For Effectivity: `Alfresco / Schedule / triggerGroup / MonitoredCronTrigger / triggerMakeDocsEffective / Operations / executeNow`
  * For Obsolete: `Alfresco / Schedule / triggerGroup / MonitoredCronTrigger / triggerMakeDocsObsolete / Operations / executeNow`
1. Click the `executeNow` button at the top of the screen
1. Watch the alfresco.log.  You should see the output of the makeDocsEffective job.

## Documentum
1. Login to DA as an admin user.
1. Navigate to `Administration / Job Management / Jobs`
1. Locate the `tsg_promote_effective` job.  Right click it and select 'run'.
1. Watch the JMS log.  You should see output of the make docs effective method.

## Generic Scheduling Linux
1. Create a cron file which will be executed
1. Have the cron file make a curl request to the OCMS endpoint
1. Update the crontab file to execute the cron file every X minutes/hours