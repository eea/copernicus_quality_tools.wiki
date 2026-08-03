################
EU-Hydro Hydro-BAS vector (prototype product definition for IE/NIR)
################

This product consists of twelve vector layers across six levels (L2–L7), each with a standard and a cartographic variant: BAS_L2, BAS_L2_CARTO, BAS_L3, BAS_L3_CARTO, BAS_L4, BAS_L4_CARTO, BAS_L5, BAS_L5_CARTO, BAS_L6, BAS_L6_CARTO, BAS_L7, BAS_L7_CARTO.

The vector layers must be provided in GPKG (Geopackage) or FGB (FlatGeoBuf) format.

.. contents:: The `product definition <https://github.com/eea/copernicus_quality_tools/blob/master/product_definitions/clms_euhydro_bas_ie_nir.json>`_ contains following checks:
    :depth: 1



*************
vector.unzip
*************

**Check description**: Delivery file can be unzipped. 

**Required check**, the check cannot be skipped. 



*************
vector.naming
*************

**Check description**: Naming is in accord with specification. 

**Required check**, the check cannot be skipped.

**Naming convention**: 

The filename must match pattern: 

.. code-block::

  +-- clms_euhydro_bas_<aoi_code>_<version>[0-9]{2} e.g.: clms_euhydro_bas_ie_nir_v01.gpkg or clms_euhydro_bas_ie_nir_v01.fgb

where
 * <aoi_code> is the delivery AOI code;  
 * <version> is the major release version code;

Layer names within the file must match:

.. code-block::

  BAS_L2:        bas_l2_<aoi_code>
  BAS_L2_CARTO:  bas_l2_carto_<aoi_code>
  BAS_L3:        bas_l3_<aoi_code>
  BAS_L3_CARTO:  bas_l3_carto_<aoi_code>
  BAS_L4:        bas_l4_<aoi_code>
  BAS_L4_CARTO:  bas_l4_carto_<aoi_code>
  BAS_L5:        bas_l5_<aoi_code>
  BAS_L5_CARTO:  bas_l5_carto_<aoi_code>
  BAS_L6:        bas_l6_<aoi_code>
  BAS_L6_CARTO:  bas_l6_carto_<aoi_code>
  BAS_L7:        bas_l7_<aoi_code>
  BAS_L7_CARTO:  bas_l7_carto_<aoi_code>



****************
vector.attribute
****************

**Check description**: Attribute table check. 

**Required check**, the check cannot be skipped. 

**Requirements**: 

Required attributes for layers ``BAS_L2``, ``BAS_L3``, ``BAS_L4``, ``BAS_L5``, ``BAS_L6``, ``BAS_L7``:
 * ``"hybas_id": "string"``
 * ``"next_down": "string"``
 * ``"sub_area_skm": "real"``
 * ``"upland_skm": "real"``
 * ``"dist_dn_km": "real"``
 * ``"ord_stra": "integer"``
 * ``"ord_shre": "integer"``
 * ``"ord_hack": "integer"``
 * ``"ord_hack_id": "integer"``
 * ``"grid_code": "integer"``
 * ``"strm_id": "integer"``

Ignored: ``"objectid"``, ``"dist_up_km"``

Required attributes for layers ``BAS_L2_CARTO``, ``BAS_L3_CARTO``, ``BAS_L4_CARTO``, ``BAS_L5_CARTO``, ``BAS_L6_CARTO``, ``BAS_L7_CARTO``:
 * ``"hybas_id": "string"``
 * ``"next_down": "string"``
 * ``"sub_area_skm": "real"``
 * ``"upland_skm": "real"``
 * ``"dist_dn_km": "real"``
 * ``"ord_stra": "integer"``
 * ``"ord_shre": "integer"``
 * ``"ord_hack": "integer"``
 * ``"ord_hack_id": "integer"``
 * ``"grid_code": "integer"``
 * ``"strm_id": "integer"``
 * ``"carto": "string"``

Ignored: ``"objectid"``, ``"dist_up_km"``


*************
vector.epsg
*************

**Check description**: CRS (Projection) check. 

**Required check**, the check cannot be skipped. 

**Requirements**:

* All layers must be assigned spatial reference system ``EPSG: 3035`` (ETRS89 ETRS-LAEA equal-area projection);


****************
vector.import2pg
****************

**Check description**: Data can be imported into database

**Required check**, the check cannot be skipped. 



*************
vector.unique
*************

**Check description**: Unique attribute check.  

**Optional check**, the check may be skipped.

**Requirements**:  
The combination of columns ``hybas_id``, ``strm_id``, ``grid_code`` must be unique for each input/row in all layers.

Parameters:   
 * ``"unique_keys": ["hybas_id", "strm_id", "grid_code"]``;



*************
vector.enum
*************

**Check description**: Valid codes. 

**Optional check**, the check may be skipped.

**Requirements**:

Set of valid codes for attribute ``carto`` (layers ``BAS_L2_CARTO``, ``BAS_L3_CARTO``, ``BAS_L4_CARTO``, ``BAS_L5_CARTO``, ``BAS_L6_CARTO``, ``BAS_L7_CARTO``):   

.. code-block::

 "YES", "NO";  



***************
vector.geometry
***************

**Check description**: Geometries are valid. 

**Optional check**, the check may be skipped.

**Requirements**:   

Feature satisfying general requirements (all layers): 

* Feature with valid geometries as defined by Open Geospatial Consortium's OpenGIS specification.   
* For each feature with invalid geometry the invalid geometry reason (i. e. self-intersection) and invalid geometry location can be found in the attachment error table.   

NOTE: Ring self-intersections while considered valid by ArcGIS are also reported as errors by the QC Tool. 
;


********************
vector.mmu_multipart
********************

**Check description**: Minimum mapping unit (multipart polygon check). 

**Optional check**, the check may be skipped.

**Requirements**:  

The minimum mapping unit (MMU) for any feature (including multipart polygons) is 5000 m².

Applies to all layers (``BAS_L2`` – ``BAS_L7`` and their ``_CARTO`` variants).


*************
vector.mmw
*************

**Check description**: Minimum mapping width. 

**Optional check**, the check may be skipped.

**Requirements**:

The minimum mapping width check is configured with a threshold of 10 metres for all layers (``BAS_L2`` – ``BAS_L7`` and their ``_CARTO`` variants).

The general and exception conditions are both set to ``FALSE``, meaning no features are selected for evaluation by this check in the current configuration.

