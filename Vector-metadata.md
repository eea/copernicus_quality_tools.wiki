Vector metadata
===============

All vector product deliveries must contain an INSPIRE-compliant XML metadata document.
The metadata document must be compliant with specifications: ISO TC 211, ISO 19115 and the EEA Metadata Standard for Geographic Information (EEA-MSGI).
EEA-MSGI has been developed by EEA to meet needs and demands for interoperability of metadata.
EEA’s standard for metadata is a profile of the ISO 19115 standard for geographic metadata and contains more elements than the minimum required to comply the INSPIRE metadata regulation.
Detailed conceptual specifications on EEA-MSGI and other relevant information on metadata can be found online at http://www.eionet.europa.eu/gis. 

* Geodatabase deliveries: one XML document per delivery named ``<geodatabase_directory>.xml`` where ``geodatabase_directory`` is the name of the geodatabase, e.g. ``clc2012_mt.gdb.xml``;

* Shapefile deliveries: one XML document per each shapefile layer, e.g. ``DK001L2_KOBENHAVN_UA2012.shp.xml``, ``DK001L2_KOBENHAVN_UA2006.shp.xml``;

INSPIRE compliancy of the XML document is checked using the European Commission INSPIRE geoportal validator at http://inspire-geoportal.ec.europa.eu/validator2/.


Riparian zones
--------------

ISO TC 211 compliant metadata document according to INSPIRE metadata standards in XML format.
Reference: "RZ product specifications (short version)":https://github.com/eea/copernicus_quality_tools/blob/dev/documentation/RZ_Product_Specifications.pdf


Natura 2000
-----------

ISO TC 211 compliant metadata document according to INSPIRE metadata standards in XML format.
Reference: "Natura 2000 technical specifications (short version)":https://land.copernicus.eu/user-corner/technical-library/n2k-technical-specifications