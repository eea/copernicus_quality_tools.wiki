Raster completeness
====================

A raster delivery must have complete coverage inside the specified mapping area.
The mapped area is defined by a raster mask file (part of the QC tool's boundary package).

Raster cell satisfying general requirements:

* cell with value not equal to ``NoData`` inside the mapping area;
* cell with value equal to ``NoData`` outside the mapping area;


Raster masks used in completeness check by product
--------------------------------------------------

The boundary package contains four raster masks:

* Water and wetness raster mask (20m resolution), used with HRL water and wetness 20m (waw_020m) product;
* Water and wetness raster mask (100m resolution), used with HRL water and wetness 100m (waw_100m) product;
* Default raster mask (20m resolution), used with all other 20 metre resolution raster products;
* Default raster mask (100m resolution), used with all other 100 metre resolution raster products;

See also [[Boundaries]] for detailed specification of the boundary file format.