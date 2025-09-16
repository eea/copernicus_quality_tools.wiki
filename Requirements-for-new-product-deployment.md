To ensure the smooth roll-out of the new product specification for CLMS QC TOOL, the development team needs to be provided with the following information and data:

* The request has to be made at least 3 months in advance

**How to interact the QC TOOL:**
* Preferred QC TOOL instance (Self-deployed x EEA-hosted)
  * in case of self-deployed instance, how many workers do you plan to run in parallel?
* Preferred method of delivery handling (uploading ZIP archives x registering S3 deliveries)
* Preferred tool interface (UI x API)

**Technical specifications of the product:** 
* Official product technical specification document (including the naming convention)
* List of required layers and specifications of their type (vector x raster)
* List of delivery units
  * existing system: for example, EEA38 100m or EEA39 100m grid
  * new system of delivery units: boundary package dataset needs to be provided
* Proposal of check sequence for each layer based on the list of available checks (see [[Vector checks]] and [[Raster checks]]).
  * in case of a new release of already deployed product, confirm that there are no changes in the list of checks

**Provision of testing data:**
* At least 3 samples for each layer checked
* For s3 deliveries: access to s3 bucket with sample data
* For tiled S3 deliveries running in n parallel runs, we need a sample dataset with a minimum size of 3n.
* For tiled S3 deliveries with MMU check, the sample dataset should contain clusters of 9 neighbouring delivery units