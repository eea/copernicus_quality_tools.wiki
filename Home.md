# CLMS QC Tool Documentation

QC Tool is an online tool designed to quality-check map layers to be submitted to the EEA. All map layers published by the EEA need to follow certain common specifications and formats. QC Tool can check that the map layers conform to those technical standards and therefore it facilitates the process of acceptance of new map layers/products by the EEA and minimises the number of times when layers need to be returned to the producer in order to be corrected before final acceptance. 

QC Tool has been developed and is maintained by the ETC DI partner Gisat s.r.o.

This Help manual provides documentation about the QC Tool and guidance to the users of this online tool.

QC Tool is licensed under the [EUPL, Version 1.2](https://github.com/eea/copernicus_quality_tools/blob/rc/LICENSE).

## How to use QC Tool

The service is publicly available at: https://qc-copernicus.eea.europa.eu/ Demo login is user: guest, password: guest.


* **User Guide**
(This section describes the basic functions of the tool and how to use it.)

  *  [[Starting the Tool]]
  *  [[Data Preparation and Upload]]
  *  [[S3 deliveries]]
  *  [[Running the Quality Control Jobs]]
  *  [[Results and Assessment]]
  *  [[Hash Checksum of a Delivery]]
  *  [[Troubleshooting / Known Issues]]

* **Admin Guide**
(This section talks about the extended functionality of users signed in as administrators.)

  *  [[Admin Functions]]
  *  [[Boundaries]]

* **Developer Guide**
(This section explains how to automate running QC tool jobs using the API and how to customize a local QC tool installation)
  * [[CLMS QC Tool API]]
  * [[API Endpoints]]
  * [[INSPIRE validator service]]
  * [[Collecting JSON reports]]

## Checks
* [[Vector checks]]
* [[Raster checks]]
* [[Boundaries]]
* [[Terminology]]
* [[Symbolic layer names]]
* [[Partitioned layer]]

## Products
* [[Vector products]]
  *  [[CORINE Land Cover]]
     * [[CORINE Land Cover 2006-2012]]
     * [[CORINE Land Cover 2012-2018]]
  *  [[Natura 2000]]
     * [[Natura 2000 2006]]
     * [[Natura 2000 2012]]
     * [[Natura 2000 2018]]
     * [[Natura 2000 2006-2012 change]]
     * [[Natura 2000 2012-2018 change]]
  *  [[Riparian Zones]]
     * [[Riparian Zones 2012]]
     * [[Riparian Zones 2012-2018]]
  *  [[Coastal Zones]]
     * [[Coastal Zones 2012]]
     * [[Coastal Zones 2018]]
     * [[Coastal Zones Change 2012-2018]]
  *  [[Urban Atlas]]
     * [[Urban Atlas 2012]]
     * [[Urban Atlas 2018]]
     * [[Urban Atlas 2021]]
     * [[Urban Atlas 2024]]
     * [[Urban Atlas Change 2012-2018]]
     * [[Urban Atlas Change 2018-2021]]
     * [[Urban Atlas Change 2021-2024]]
     * [[Urban Atlas 2018 Street Tree Layer]]
  *  [HRL Small Woody Features 2015: Vector Raster 5m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-2015:-Vector-Raster-5m)
  *  [HRL Small Woody Features 2018: Vector Raster 5m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-2018:-Vector-Raster-5-m)

* [[Raster products]]
  *  [[HRL Imperviousness]]
  *  [[HRL Tree Cover and Forest]]
  *  [[HRL Grassland]]
  *  [[HRL Water and Wetness]]
  *  [HRL Small Woody Features 2015: Raster 100m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-2015:-Raster-100m)
  *  [[HRL Small Woody Features 2015: Raster 100m]]
  *  [HRL Small Woody Features 2015: Vector Raster 5m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-2015:-Vector-Raster-5m)
  *  [HRL Small Woody Features 2018: Raster 100m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-2018:-Raster-100-m)
  *  [HRL Small Woody Features change 2018: Raster 100m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-change-2018:-Raster-100-m)
  *  [HRL Small Woody Features 2018: Vector Raster 5m](https://github.com/eea/copernicus_quality_tools/wiki/HRL-Small-Woody-Features-2018:-Vector-Raster-5-m)
  *  [[Urban Atlas 2012 Building Heights]]

