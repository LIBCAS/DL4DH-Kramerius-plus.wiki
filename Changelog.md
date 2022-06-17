## v1.6.0
- extracted business logic into a new, separate `service` module
- implemented option to define a jobName in JobPlan and JobEvent
- improved architecture of module for creating Steps
- implemented automatic generation of `created` and `updated` fields when saving objects to MongoDB
- Export job split into separate jobs for every export type
- reimplementation of export jobs for batching exports
- implemented new export jobs EXPORT_ALTO and EXPORT_TEXT
- changed ExportApi endpoints to correspond with new export jobs
- fixed Filters not used for filtering in exporting jobs
- fixed Sorting not used for sorting in exporting jobs
- joined CSV and TSV exports in one, with option to define delimiter
- implemented option to publish/unpublish publications
- implemented API for fetching publications based on lastModifiedDate of isPublished field
- changed InfoApi - joined methods into one, changed format
- added JobEvent field to Export entity, implemented API for finding export by jobEventId
- UI: fixed creating duplicit configuration when editing `Prepsat existujici` checkbox
- UI: added option to define JobName in job plans
- UI: implemented new Export options
- UI: implemented Publishind/Unpublishing of publications
- UI: joined CSV/TSV exporting option with delimiter

## v1.5.0
- added documentation to REST APIs
- implemented JobPlan for creating plans, which allow to run multiple jobs in sequence
- changed EnrichmentApi - implemented JobConfig, separated Set<String> publicationId input from job config
- added created date attribute to publications
- fixed missing JobExecutions in jobs, that were run by other jobs
- implemented processing of Supplement model
- implemented server-side paging in exports
- fixed return code in case of wrong format in ExportApi
- changed API collection names from singular to plural
- renamed KrameriusJob job types
- implemented a validation step to enrichment jobs
- unificated enrichment job inputs to all include `override` param
- removed synchronous validation in ENRICHMENT_KRAMERIUS job
- removed `teiBodyFileId` field from Json exports
- implemented API endpoint to get detail of page
- UI: implemented creating JobPlans
- UI: improved on-demand fetching of jobs in publication detail when changing job tabs
- UI: fixed model not showing in list of publications
- UI: added current version of K+ to UI
- UI: implemented option to setup list of configurations for jobs when creating a jobPlan
- UI: changed how data is displayed in Export tab
- UI: added link from version number to WIKI Changelog

## v1.4.0
- enrichment jobs divided into smaller, independent jobs
- implemented API for working with the new smaller jobs
- fixed incorrect naming of ActiveMQ queues
- implemented server-side paging
- added default sorting for entities by created date
- added lastExecutionStatus attribute to JobEvent
- UI: implemented a more complex detail page for Publications, including corresponding jobs
- UI: added link from publication detail to job detail
- UI: added link from job detail to publication

## v1.3.0
- connected to Kramerius Register to expose information about the connected Kramerius
- fixed /api/info/kramerius API
- added /api/info/version API with information about current version and build time
- added validation of user input to EnrichmentApi

## v1.2.0
- implementation of abstract layer over Spring Batch jobs
- implementation of DTO layer
- implementation of mappings between Entities and DTOs
- implementation of a generic business layer for working with jobs
- changed API to use DTO layer

## v1.1.0
- implementation of more advanced scheduling mechaninsm (ActiveMQ + Spring Batch)
- added versioning
- integration of spring-batch
- implementation of spring-batch jobs for enriching
- implementation of spring-batch jobs for pre exporting
- integration of JMS