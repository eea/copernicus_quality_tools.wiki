# QC Tool User Guide

1. Go to website where QC tool is installed (demo is available at http://qc-tool-demo.tk)

2. Sign-in with your username and password (for testing, the Username is guest and Password is guest).

3. **Uploading files:**
  * Package your data (.tif raster, file geodatabase or shapefile) into a zip file.
  * Click *Upload ZIP File(s)*
  * Select one or more ZIP files to upload
  * The ZIP file will appear in the list of deliveries with QC status "Not checked"
  * The QC tool tries to recognize the product based on uploaded ZIP file name. 

4. **Running quality control jobs - single delivery:**
  * Click the *QC* button in the table row - this will open a job setup form.
  * In the job setup form, select the product (e.g. Riparian Zones, HRL Forest type 2012 (20m), HRL Grassland 2012 (20m)
  * (Optional step) unselect any checks which should be skipped
  * Click Run QC
  * The quality control job is started (status is _waiting_ or _running_).
  * Once completed, the final status (_passed_, _failed_ or _partial_) is shown in the table.

5. **Running quality control jobs - multiple deliveries (batch):**
  * Use the check boxes in the main page table to select one or more deliveries.
  * Click "QC all selected" button in the main toolbar.
  * In the job setup form, choose the product against which all selected deliveries should be checked.
  * (Optional step) unselect any checks which should be skipped
  * Click Run QC
  * Multiple quality control jobs are started (status is _waiting_ or _running_).
  * Once completed, the final overall result of each job (_passed_, _failed_ or _partial_) is shown in the table.

6. **Inspecting quality control results**:
  * For each uploaded and checked ZIP file, the QC status is shown:
    * passed: all checks passed, delivery can be submitted to EEA.
    * partial: some checks were skipped
    * failed: some checks are not OK (e.g. there are missing attributes or incorrect geometries)
  * Clicking on the _QC status_ link shows the detailed QC results.
  * The result page also contains:
    * json report - check results in machine-readable format
    * PDF report - this report can be downloaded for future reference
    * Attachments - attachments can be used to locate shapes with failed checks (e.g. shapes with invalid geometries or wrong class codes)
    * Each attachment is available for download as a GeoPackage (.gpkg) file with locations of problematic polygons.

7. **Job history log**:
  * The result page has a link to "job history" with a table of QC jobs run on deliveries with the same file name. Each entry in the job history page shows the overall result and a list of any checks that were skipped.

8. **Troubleshooting / Known Issues**:
  * Overall status shows "system error": This may occur in vector.overlap check if the delivery has invalid or multipart geometries. Please inspect the results of vector.geometries and vector.singlepart.
  * No progress on file upload: This might occur in case of server restart doing upload. Please refresh the page and try again.
  * Error message `A file named ..... zip already exists.`: Double-check in the deliveries table. If there is a delivery ZIP file with the same name, delete the old ZIP file before uploading the new one.
  * Result page shows "not found": The job log was deleted by the administrator or the product definition has changed.
  * vector.overlap check shows presence of overlapping polygons, although ArcGIS does not find any overlaps. This mismatch is caused by ArcGIS tolerance setting. If your data does not pass the QC tool vector.overlap check, please apply `Integrate (data management)` tool in ArcGIS on the data with XY tolerance = 1 mm. This will adjust coordinates of adjacent polygon pairs and make your data pass through QC tool's overlapping polygon checks.
  * vector.epsg check shows `missing EPSG code`: This issue occurs in shapefile (.shp) deliveries. To pass vector.epsg check, open the .prj file associated with your .shp and replace the last ]] brackets with ["AUTHORITY", 3035]].