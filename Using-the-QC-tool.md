# QC Tool User Guide

1. Go to website http://qc-tool-demo.tk

2. Sign-in with your username and password (for testing, the Username is guest and Password is guest).

3. Uploading files:
  * Package your data (.tif raster, file geodatabase or shapefile) into a zip file.
  * Click *Upload ZIP File(s)*
  * Select one or more ZIP files to upload
  * The ZIP file will appear in the list of deliveries with QC status "Not checked"

4. Running quality control jobs:
  * Click the *QC* button in the table row - this will open a job setup form.
  * In the job setup form, select the product (e.g. Riparian Zones, HRL Forest type 2012 (20m), HRL Grassland 2012 (20m)
  * (Optional step) unselect any checks which should be skipped
  * Click Run QC
  * The quality control job is started (status is _waiting_ or _running_).
  * Once completed, the final status (_passed_, _failed_ or _partial_) is shown in the table.

5. Inspecting quality control results:
  * For each uploaded and checked ZIP file, the QC status is shown:
    * passed: all checks passed, delivery can be submitted to EEA.
    * partial: some checks were skipped
    * failed: some checks are not OK (e.g. there are missing attributes or incorrect geometries)
  * Clicking on the _QC status_ link shows the detailed QC results.
  * The result page also contains:
    * json report - check results in machine-readable format
    * PDF report - this report can be downloaded for future reference
    * Attachments - attachments can be used to locate shapes with failed checks (e.g. shapes with invalid geometries or wrong class codes)
    * Each attachment is available for download as a ZIP file containing a .shp with locations of problematic polygons.