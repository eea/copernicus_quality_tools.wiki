Vector MMW
==========

Presence of features violating MMW (minimum mapping width) requirements should not result in failed check status.
Features with MMW infractions should be reported as warnings.


Corine land cover
-----------------

all layers:

* feature satisfying general requirements:

  * feature with minimum width greater than 100 metres;

Reference:

* CLC 2012 validation report, issue 1.4, https://land.copernicus.eu/user-corner/technical-library/clc-2012-validation-report-1, chapter 1.1;


Urban atlas
-----------

revised and reference layers:

* feature satisfying general requirements:

  * feature with minimum width greater than 10 metres;

* feature satisfying exceptional requirements:

  * linear structures (class ``1.2.2.x``) having a minimum width smaller than 10 m over a distance of up to 50 m.
 
Reference:

* Urban atlas mapping guide, https://land.copernicus.eu/user-corner/technical-library/urban-atlas-2012-mapping-guide-new, chapter 4.2.9 minimum mapping units;
 

Riparian zones
--------------
 
* feature satisfying general requirements:

  * feature with minimum width greater than 10 metres.

Reference:

* RZ product specifications (short version), September 2015, https://github.com/eea/copernicus_quality_tools/blob/dev/documentation/RZ_Product_Specifications.pdf;


Natura 2000
-----------
 
* feature satisfying general requirements:

  * feature with minimum width greater than 10 metres.

Reference:

* Natura 2000 product specification (short version), November 2015, https://land.copernicus.eu/user-corner/technical-library/n2k-technical-specifications, section 3.1 specification of natura 2000 land use and land cover product;