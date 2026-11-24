* For each uploaded and checked delivery, the QC status is shown (‘a’ on figure 1).
  * Validated: all checks passed, delivery can be submitted to EEA
  * Partial: some checks were skipped
  * Failed: one or more of the checks have not passed (e.g. there are missing attributes or incorrect geometries, see the reports)
* Click on the hyperlink 'QC result' (‘b’ on figure 1) to view detailed results, this will display a result page with the list of all the checks (see figure 2).
* QC status in detailed report: ok, cancelled, aborted, … 
* The result page also contains:
  * JSON / PDF Report download button (‘a’ on figure 2)
  * Attachments (by each check in the ‘Attachments’ column)- attachments can be used to locate shapes with failed checks (e.g. shapes with invalid geometries or wrong class codes). Each attachment is available for download as a GeoPackage (.gpkg) file with locations of problematic polygons.
* The “STATUS” column in the delivery table also contains a “QC history” link (‘c’ on figure 1) leading to a table of QC jobs run on deliveries with the same file name (figure 3). Each entry in the job history page shows the overall result and a list of any checks that were skipped.

<img width="919" height="526" alt="status" src="https://github.com/user-attachments/assets/f584131d-18ae-4193-8049-1ab87a1cd291" />

_Fig. 1: QC job status_

<img width="932" height="688" alt="job_result" src="https://github.com/user-attachments/assets/5504b071-18de-4e46-a5f3-ede2e78f1be7" />

_Fig. 2: QC job result page_

<img width="922" height="516" alt="job_history" src="https://github.com/user-attachments/assets/908cf5d3-241a-4c1e-b977-69ad513af27d" />

_Fig. 3: QC job history page_


