Symbolic layer names
====================

A product can have more than one layer defined.
Every check needs to know what layer it should perform the checking on.
It is specified in product definition.
Moreover, some checks check actual layer against another layer, eg. against boundary.
For all the above, the implementation introduces symbolic names of layers.
v1 check is then responsible for assigning such symbolic names to layers present in a delivery.


Corine land cover
-----------------

* initial / revised / old;
* reference / current / final / new;
* change / clc-changes.


Urban Atlas
-----------

* boundary;
* revised;
* extension;
* combined;
* reference / current;
* change.


Natura 2000
-----------

* n2k;


Riparian zones
--------------

* rpz;