URBAN ATLAS
The Urban Atlas provides pan-European comparable land use and land cover data for Functional Urban Areas (FUA). 
Urban Atlas 2006: 319 FUAs with more than 100,000 inhabitants
Urban Atlas 2012: 785 FUAs covering EU28 + EFTA countries + West Balkans + Turkey. 

There are several product layers which can be run through the QC Tool: 
1.	Urban Atlas 2012 status (UA)
2.	Urban Atlas 2018 status (UA)
3.	Urban Atlas Change 2012-2018

Vector checks
=============


vector.unzip
-----------------

**Check description**: Delivery file can be unzipped. 

**Required check**, the check cannot be skipped. 


vector.naming
-------------------

**Check description**: Naming is in accord with specification. 

**Required check**, the check cannot be skipped. 

**Requirements**: Each Urban Atlas product must be in geodatabase format. The geodatabase must contain one feature dataset with one feature class. 

**Naming convention**: 
1.	Urban Atlas 2012 status (UA)

* the filename must match regex: 
Geodatabase name: <FUAcode>_<FUAname>_UA2012.gdb
Feature dataset name: <FUAcode>_<FUAname>_UA2012
Feature class name: <FUAcode>_<FUAname>_UA2012

  * <FUAcode> is the code of the functional urban area;
  * <FUAname> is the name of the functional urban area;
  * example of filename: 
+-- DK001L2_KOBENHAVN_UA2012.gdb/
    +-- DK001L2_KOBENHAVN_UA2012/
        +-- DK001L2_KOBENHAVN_UA2012


2.	Urban Atlas 2018 status (UA)

* the filename must match regex: 
Geodatabase name: <FUAcode>_<FUAname>_UA2018.gdb
Feature dataset name: <FUAcode>_<FUAname>_UA2018
Feature class name: <FUAcode>_<FUAname>_UA2018

  * <FUAcode> is the code of the functional urban area;
  * <FUAname> is the name of the functional urban area;
  * example of filename: 
+-- DK001L2_KOBENHAVN_UA2018.gdb/
    +-- DK001L2_KOBENHAVN_UA2018/
        +-- DK001L2_KOBENHAVN_UA2018

3.	Urban Atlas Change 2012-2018

* the filename must match regex: 
Geodatabase name: <FUAcode>_<FUAname>_Change_2012_2018.gdb
Feature dataset name: <FUAcode>_<FUAname>_Change_2012_2018
Feature class name: <FUAcode>_<FUAname>_Change_2012_2018

  * <FUAcode> is the code of the functional urban area;
  * <FUAname> is the name of the functional urban area;
  * example of filename: 
+-- DK001L2_KOBENHAVN_Change_2012_2018.gdb/
    +-- DK001L2_KOBENHAVN_Change_2012_2018/
        +-- DK001L2_KOBENHAVN_Change_2012_2018


vector.attribute
---------------------

**Check description**: Attribute table check. 

**Required check**, the check cannot be skipped. 

Urban Atlas, geodatabase
------------------------

Attributes common to all layers:

* ``country, String(length=50)``, country 2-letter code, e.g. DK;
* ``cities, String(length=254)``, FUA name, e.g. København;
* ``fua_or_cit, String(length=254)``, FUA  identifier, e.g. DK001L2;
* ``prod_date, String(length=4)``, map production year, e.g. 2015;
* ``shape_length, Double(precision=8)``, length of the polygon in m;
* ``shape_area, Double(precision=8)``, area of the polygon in m2;

Additional attributes by particular layer:

* revised layer:

  * ``code2006, String(length=7)``, 2006 LULC code, e.g. 50000;
  * ``item2006, String(length=150)``, LULC class, e.g. water;

* reference layer:

  * ``code2012, String(length=7)``, LULC class, e.g. 50000;
  * ``item2012, String(length=150)``, LULC class, e.g. water;
  * ``ident, String(length=30)``, unique identifier, e.g. 16-DK001L2;

* combined layer:

  * ``code2006, String(length=7)``, 2006 LULC code, e.g. 50000;
  * ``item2006, String(length=150)``, LULC class, e.g. water;
  * ``code2012, String(length=7)``, LULC class, e.g. 50000;
  * ``item2012, String(length=150)``, LULC class, e.g. water;
  * ``ident, String(length=30)``, unique identifier, e.g. 16-DK001L2;

* change layer:

  * ``code2006, String(length=7)``, 2006 LULC code, e.g. 50000;
  * ``item2006, String(length=150)``, LULC class, e.g. water;
  * ``code2012, String(length=7)``, LULC class, e.g. 50000;
  * ``item2012, String(length=150)``, LULC class, e.g. water;
  * ``ident, String(length=30``, unique identifier, e.g. 16-DK001L2;


vector.epsg
----------------

**Check description**: CRS (Projection) check. 

**Required check**, the check cannot be skipped. 

**Requirements**:

* The vector must be assigned spatial reference system EPSG: 3035 (ETRS89 ETRS-LAEA equal-area projection);


vector.import2pg
-----------------------

**Check description**: x. 

**Required check**, the check cannot be skipped. 

**Requirements**:

* x;

vector.unique
-------------------

**Check description**: Unique attribute check. 

**Optional check**, the check may be skipped.

**Requirements**:

* reference, combined and change layers: 
•	ident, String(length=30), e.g. 16-DK001L2;
The revised layer does not have any unique attribute. 
;


vector.enum
-----------------

**Check description**: Valid codes. 

**Optional check**, the check may be skipped.

**Requirements**:
