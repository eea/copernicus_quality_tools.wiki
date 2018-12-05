Vector MMU
==========

*Boundary* for the purpose of vector MMU requirements means virtual geometry which is created by applying postgis ST_Union() to all features of chosen layer.
If the layer being checked represents status layer, then the chosen layer is the same layer.
If the layer being checked represents change layer, then the chosen layer is specified by parameter denoting some status layer.
Thus, boundary here has no relation to any already existing layer, eg. layer being part of the delivery.
Such boundary definition applies to all products hereunder.

E.g. in Corine land cover such boundary corresponds to the boundary of mapping area which loosely correlates to country's territory.


Corine land cover
-----------------

initial and reference layers:

* feature satisfying general requirements:

  * feature having area >= 25ha;

* feature satisfying exceptional requirements:

  * feature touching the boundary by a line;

change layer:

* feature satisfying general requirements:

  * feature having area >= 5ha;

* feature satisfying exceptional requirements:

  * feature touching the boundary by a line;
  * feature participating in a *complex change* if the total area of all the participating features is >= 5ha;

Reference:

* Corine land cover 2012, Final validation report, Issue 1.4, [https://land.copernicus.eu/user-corner/technical-library/clc-2012-validation-report-1 ];

  * chapter 1.1. Products to be validated;

* CLC2006 technical guidelines, EEA Technical report, No 17/2007, [https://land.copernicus.eu/user-corner/technical-library/CLC2006_technical_guidelines.pdf ];

  * chapter 1.2 Main technical parameters of Corine land cover;
  * chapter 10.3.2 Mapping specifications;


Urban Atlas
-----------

revised and reference layers:

* feature satisfying general requirements:

  * feature of the class ``1.2.2.x``;
  * feature of the class ``1`` having area >= 0.25ha;
  * feature of the class ``2-5`` having area >= 1ha;
  * feature of the class ``9``;

* feature satisfying exceptional requirements:

  * feature touching a feature of the class ``9`` by a line;
  * feature touching the boundary by a line and having area >= 100m2;

* feature satisfying warning requirements:

  * feature touching a feature of the class ``1.2.2.x`` by a line and having area >= 500m2;
  * feature touching a feature of the class ``1.2.2.x`` by a line and touching the boundary by a line and having area >= 100m2 (this requirement is already covered by the exception requirement);

change layer:

* feature satisfying general requirements:

  * feature of the class ``1`` in the final year having area >= 0.1ha;
  * feature of the class ``2-5`` in the final year having area >= 0.25ha;

* feature satisfying exceptional requirements:

  * feature of the class ``1.2.2.x`` in any year;

Reference:

* Mapping guide v4.7 for a European Urban Atlas, [https://land.copernicus.eu/user-corner/technical-library/urban-atlas-2012-mapping-guide-new ];

  * chapter 4.2.9. Minimum mapping units;
  * chapter 4.7. Description of mapping units for the urban atlas change layer (LULC change layer);


Riparian zones
--------------

* feature satisfying general requirements:

  * feature having area >= 0.5ha;

* feature satisfying exceptional requirements:

  * feature touching the boundary by a line and having area >= 0.2ha;
  * linear features (roads, railways, rivers) having area >= 0.1ha;
  * feature which is completely covered by an Urban Atlas Core Region and having area >= 0.25ha;

Notes:

* linear feature has code ``1.2.1.1`` or ``1.2.1.2`` or ``9.1.1.x``;
* non-null value of the attribute ``UA`` declares that the feature is completely covered by an Urban Atlas Core Region.

Reference:

* Riparian Zones, Final Nomenclature guideline, Issue 3.0, [https://land.copernicus.eu/user-corner/technical-library/RZ_CS3_17_Nomenclature_Guideline_I30.pdf ];

  * chapter 4. Mapping rules, Minimum Mapping Unit (MMU) / Minimum Mapping Width (MMW);


Natura 2000
-----------

* feature satisfying general requirements:

  * feature having area >= 0.5ha;

* feature satisfying exceptional requirements:

  * feature touching the boundary by a line and having area >= 0.1ha;
  * feature participating in a _complex change_ if the total area of all the participating features is >= 0.5ha;
  * linear feature (road, railway, river) having area >= 0.1ha;
  * urban feature (except road or railway feature) touching road or railway feature and having area >= 0.25;

Notes:

* linear feature (road, railway, river) has code ``1.2.1.x`` or ``1.2.2.x`` or ``9.1.1`` or ``9.1.2``;
* road or railway feature has code ``1.2.1.x`` or ``1.2.2.x``;
* urban feature has code ``1.x``.

Reference:

* Natura 2000 Mapping, Nomenclature and mapping guideline, Issue 1.3, [https://land.copernicus.eu/user-corner/technical-library/N2K_Nomenclature_Guidelines.pdf ];

  * chapter IV. Mapping rules, Minimum Mapping Unit (MMU) / Minimum Mapping Width (MMW);