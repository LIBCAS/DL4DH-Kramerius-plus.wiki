## v1.0.4
- FE: Fixed history when navigating through pages
- FE: Added paging information to url
- FE: Added TanstackQuery for optimized data fetching
- Fixed data overriding on enrichment requests for already enriched publications
- FE: Fixed publication filters
- FE: Improved actions in publication grid

## v1.0.3
- FE: Added publicationIds to request details
- Implemented enrichment request cancelling
- FE: Fixed request state not propagating correctly
- BE: Fixed warnings for missing equals and hashcodes for Params, TeiParams and Filter classes
- Optimized ExportRequests fetching from /list API

## v1.0.2
- Handled possible launch errors
- Do not allow multiple jobs of same type and same publication to run at the same time
- FE: Showed launch error in job detail page
- FE: Fixed problems with page refreshing
- FE: Removed list of `publicationIds` in export modal window, added number of exported publications
- FE: Upgraded library `mui-data-grid` to v6
- FE: Enabled configurable page size
- FE: Disabled sorting in grid
- Fixed override param not working
- FE: Fixed different page paddings

## v1.0.1
- FE: Added dedication to Info
- FE: Fixed protected pages still shown after logout
- FE: Flattened navbar, removed Home
- FE: Added more data to publication detail page
- FE: Removed jobs from publication detail page
- BE: Fixed `modsMetadata` not being saved
- FE: Added table toolbar
- FE: Added modal window for `ModsMetadata`
- FE: Added modal window for `Paradata`
- Implemented bulk publish/unpublish
- BE: Removed unused API for `/jobs/list`
- Fixed error when opening export detail
- Changed ModsMetadata fields from simple types to collections
- Changed input data format sent into TEI Converter
- FE: Added format column in Export requests

## v1.0.0
- changed APIs
- reworked EnrichmentRequests
- reworked ExportRequests
- FE: unified Grids with custom Grid component
- added Grid action buttons
- fixed Buttons to use Link component
- fixed filtering in ExportRequest
- added option to set name of ExportRequest
- added request name to every nested job parameters
- fixed bug when creating request without name
- fixed TeiExport bugs

## v0.11.0
- Added more sophisticated error handling
- Fixed NDK enrichment
- FE: fixed incorrect paging information
- FE: Added error message to job event even when no steps exists

## v0.10.0
- Implemented bulk exports and export requests
- Fixed creation of enrichment requests
- Added `owner` fields on requests
- Removed API for creating a single JobEvent
- Fixed formatting bug in CSV exports when `"` is a token
- Fixed next jobEvent in JonPlan is ran before previous JobEvent is finished
- Fixed exports without publications
- Renamed JobConfig classes to JobDesign so they don't clash with JobConfigDtos
- Added API for EnrichmentRequest, ExportRequest
- Nested publications are now enriched withing one jobEvent
- Support for exporting nested publications
- FE: Compact navbar
- FE: List/Detail page for EnrichmentRequests
- FE: List/Detail page for ExportRequests
- FE: Added option to select multiple publications for BulkExport
- FE: Added `format` column to list of ExportRequests

## v0.9.0
- secured REST APIs with Keycloak integration
- fixed exports of non-enriched publications
- fixed bug with too long `JobParameters`
- added `dependentOn` validation for jobs
- implemented option to stop jobs
- implemented option to restart jobs
- fixed empty TEI export
- fixed `created` field value not being generated on enrichment
- separated TEI params in `TeiJobConfig` from `Params` to `teiExportParams` field
- implemented system authorization for Feeder
- fixed default `JobEvent` status after creation from `STARTING` to `CREATED`
- UI: fixed random CSS breaking
- UI: upgraded to react-router v6, fixed routing bugs
- UI: added option to Stop and Restart jobs
- FE: implemented login/logout with keycloak
- FE: exports download without opening new window, added authorization header
- FE: added link to Kramerius publication from publication detail page

## v0.8.0
- added validation for PDF publications to `ENRICHMENT_KRAMERIUS` job
- added custom `ExitCode`s in case of any expected exception to `JobExecution` and `StepExecution`
- added `lastExecutionExitCode` and `lastExecutionExitDescription` to JobEvent
- fixed integration to https://api.registr.digitalniknihovna.cz/ for getting metadata about Kramerius
- allowed to parse `donator` field as both `String` and `Collection<String>`
- added `runErrorMessage` and `runErrorStackTrace` to `JobEvent` for storing exceptions, which can occur before a `JobExecution` is created (which could leave `JobEvent` in `CREATED` state even though it's not in the ActiveMQ queue anymore)
- replaced custom mongo repository implementations with Spring Data repositories
- reimplemented generic `Params` for mongo querying
- implemented `ENRICHMENT_PUBLICATION_MODS` step in `ENRICHMENT_EXTERNAL` job for extracting and storing MODS metadata
- new implementation of `JobLauncher`, so all the validation and possible errors happen before the JobEvent or JobExecution is actually created and enqueued to ActiveMQ
- added automatic OpenAPI swagger version based on Kramerius+ version
- UI: Added alert to `JobEvent` detail in case of an existing `runErrorMessage`
- UI: Added error message to toast on failed validation

## v0.7.0
- changed paradata class hierarchy
- implemented listener for saving paradata to publication after steps
- removed paradata objects from Page class
- creating EnrichmentPlans (with same configuration) instead of just jobEvents for child publications
- fixed error when too many messages in queue
- fixed ordering of messages in queue
- fixed multithreaded message processing
- fixed 404 when fetching alto
- added option to define missingAltoStrategy in ENRICHMENT_EXTERNAL job
- added option to configure default URL in case www.registr.digitalniknihovna.cz is down
- implemented basic JobEvent and Publication filtering
- implemented EnrichmentRequest entity
- UI: improved responsiveness of pages
- UI: improved enrichment detail page
- UI: added option to configure missingAltoStrategy
- UI: implemented basic JobEvent and Publication filtering options
- UI: separated JobEvent detail page from list page
- UI: translated enum values of KrameriusJob

## v0.6.0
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

## v0.5.0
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

## v0.4.0
- enrichment jobs divided into smaller, independent jobs
- implemented API for working with the new smaller jobs
- fixed incorrect naming of ActiveMQ queues
- implemented server-side paging
- added default sorting for entities by created date
- added lastExecutionStatus attribute to JobEvent
- UI: implemented a more complex detail page for Publications, including corresponding jobs
- UI: added link from publication detail to job detail
- UI: added link from job detail to publication

## v0.3.0
- connected to Kramerius Register to expose information about the connected Kramerius
- fixed /api/info/kramerius API
- added /api/info/version API with information about current version and build time
- added validation of user input to EnrichmentApi

## v0.2.0
- implementation of abstract layer over Spring Batch jobs
- implementation of DTO layer
- implementation of mappings between Entities and DTOs
- implementation of a generic business layer for working with jobs
- changed API to use DTO layer

## v0.1.0
- implementation of more advanced scheduling mechaninsm (ActiveMQ + Spring Batch)
- added versioning
- integration of spring-batch
- implementation of spring-batch jobs for enriching
- implementation of spring-batch jobs for pre exporting
- integration of JMS