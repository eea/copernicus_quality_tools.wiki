.. contents:: List of API Endpoints:
    :depth: 1



vector.unzip
-------------

Delivery can be unzipped
.........................

The check definition can be found `here <https://github.com/eea/copernicus_quality_tools/blob/master/src/qc_tool/vector/unzip.py>`_.

The check can not be skipped.
The result values of the check are: ``ok``, ``aborted``.

The check verifies that the delivery has been uploaded to QC tool as a valid ZIP file and the ZIP file can be successfully unzipped.


vector.naming
-------------

Naming is in accord with specification
.......................................

The check definition can be found `here <https://github.com/eea/copernicus_quality_tools/blob/master/src/qc_tool/vector/naming.py>`_.

The check can not be skipped.

The result values of the check are: ok, aborted.

The delivery must contain all prescribed layers, see dedicated page [[Symbolic layer names]].

If the delivery is supplied in the geodatabase format, there should be only one geodatabase in the zip file.
The directory of the geodatabase may be located anywhere in the directory hierarchy, eg. all examples are valid: ``clc2012_mt.gdb``, ``mt/clc2012_mt.gdb``, ``2012/mt/clc2012_mt.gdb``. Each feature class inside the geodatabase corresponds to one layer.

If the delivery is supplied in the shapefile format, there may be multiple shapefiles in the zip file.
Each shapefile corresponds to one layer.
The shapefiles may be located anywhere in the directory hierarchy, eg. all examples are valid: ``rpz_du025a_lclu2012_v1_1.shp``, ``du025a/rpz_du025a_lclu2012_v1_1.shp``, ``shapefiles/rpz_du025a_lclu2012_v1_1.shp``.

The naming conventions are case-insensitive, eg. both ``rpz_du025a_lclu2012_v1_1.shp`` and ``RPZ_DU025A_LCLU2012_v1_1.SHP`` are valid names.


