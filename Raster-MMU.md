Raster MMU
==========

Raster MMU check identifies patches with area smaller than specified MMU.
To determine if a raster cell belongs to a patch, 4-way connectivity is used (two raster cells touching only by cell corner are not considered as part of the same patch).
Minimum mapping unit (MMU check) is only applicable for 20m grassland and 20m forest type raster products.


HRL Grassland (20m) product
---------------------------

* raster cell satisfying general requirements:

  * cell with ``code=0`` in patches with area greater or equal to 1 ha (patch of 25 cells);
  * cell with ``code=1`` in patches with area greater or equal to 1 ha (patch of 25 cells);

* raster cell satisfying exceptional requirements:

  * cell of the class ``254`` (cloud or unclassified).


HRL Forest type (20m) product
-----------------------------

* raster cell satisfying general requirements:

  * forest cell in patches with area greater or equal to 0.52 ha (patch of 13 cells);
  * non-forest cell in patches with area greater or equal to 0.52 ha (patch of 13 cells).

* raster cell satisfying exceptional requirements:

  * cell of the class ``254`` (cloud or unclassified).

The MMU check is applicable both for tree covered areas and for non-tree covered areas in a 4-pixel connectivity mode, but not for the distinction of dominant leaf type within the tree-covered area for which no such minimum is set.