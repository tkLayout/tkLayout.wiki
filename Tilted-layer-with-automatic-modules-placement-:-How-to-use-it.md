There is now the possibility, within tkLayout, to generate tilted layers whose modules are automatically placed.  
On that purpose, several geometrical constraints can be defined as input, in the cfg files.  
After computation, the resulting geometry can be found on tkLayout website, on the geometry tab. The plots and table 'tilted layer with automatic placement : additional info' are notably of interest.

The bool **isTilted** specifies whether a layer is tilted or not. By default, **isTilted** is _false_.  
If **isTilted** is set to _true_, the layer is tilted. The user has to set a value to the bool **isTiltedAuto**, to define whether the tilted layer has an automatic modules placement or not.  
* If **isTiltedAuto** is set to _false_, the placement of modules within a tilted layer is not automatic. Positions and tilt angles values should be manualy set in the csv file : tkLayout/geometries/CMS_Phase2/OuterTracker/Tilted/short_layeri.csv  
* If **isTiltedAuto** is set to _true_, the placement of modules within a tilted layer is automatic.

As a result, when **isTilted** = _true_ and **isTiltedAuto** = _true_, a tilted layer with automatic modules placement is constructed. Below is explained how to use this new tkLayout option, from the cfg file point of view.  
All parameters that play a role in the tilted layer construction process are described.


### N.B. on _Tracker_ and _Barrel_ blocks

These blocks' geometrical parameters are already described in https://github.com/tkLayout/tkLayout/wiki/Configuration-files . Below are further explanations for a few of them, related to the case of the presence of a tilted layer with automatic placement within the Tracker/Barrel.

##### Parameters :

* **zError** : zError is only used for the _flat part_ of the tilted layer with automatic placement.

* **bigDelta** : bigDelta is only used for the _flat part_ of the tilted layer with automatic placement.

* **zOverlap** : zOverlap will be used for both _flat part_ and _tilted part_ of the tilted layer with automatic placement. zOverlap specifications 'deeper' in the tree (at the Layer or Ring level for example) will override this value.

* **phiOverlap** : phiOverlap should not be set for a tilted layer with automatic placement. Indeed, **numRods** is set in the cfg file for a tilted layer with automatic placement, and the resulting **phiOverlap** is calculated as output.  
If a barrel contains a tilted layer with automatic placement, please set **phiOverlap** at the layer level, for the layers that need it.

* **smallParity** : smallParity value will not be taken into account for a tilted layer with automatic placement. Indeed, smallParity will be calculated so that the last module in the flat part is at -smallDelta.

* **smallDelta** : smallDelta is only used for the _flat part_ of the tilted layer with automatic placement.

* **maxZ** : maxZ is mandatory for the moment for a tilted layer. (To be modified)  
Please note that the automatic placement can place modules with a bigger Z than maxZ for the moment though !

* **numModules** : numModules should not be set for a tilted layer with automatic placement. Indeed, setting **numModulesFlat** and **numModulesTilted** will already give all the relevant information !

* **startZMode** : mandatory set to modulecenter for a tilted layer with automatic placement. If not set, modulecenter is set by default.

* **innerRadius** : used for calculating radii for the _flat part_ of the tilted layer with automatic placement.

* **outerRadius** : used for calculating radii for the _flat part_ of the tilted layer with automatic placement.

* **phiSegments** : phiSegments should not be set for a tilted layer with automatic placement. Indeed, **numRods** is set in the cfg file for a tilted layer with automatic placement, which indicates us a resulting **phiSegments**.  
If a barrel contains a tilted layer with automatic placement, please set **phiSegments** at the layer level, for the layers that need it.



### _Layer_ block

It should look more or less like this:

Layer _layerNumber_ {

> isTilted = _value_;

> isTiltedAuto = _value_;

> numModulesFlat = _value_;

> numModulesTilted = _value_;

> numRods = _value_;

}

##### Parameters :

  * **isTilted** :
    * type : bool
    * meaning : is the layer tilted ?
    * mandatory : no
    * default value : false

  * **isTiltedAuto** :
    * type : bool
    * meaning : will the tilted layer use an automatic modules placement ?
    * mandatory : yes (if isTilted = true)
    * default value : none

  * **numModulesFlat** :
    * type : int
    * meaning : number of Z+ modules in the flat part of the tilted layer, for one rod. This should include the central module.
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * **numModulesTilted** :
    * type : int
    * meaning : number of Z+ modules in the tilted part of the tilted layer, for one rod
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * **numRods** :
    * type : int
    * meaning : number of rods within the tilted layer
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none



### _Ring_ block

It should look more or less like this:

Ring _ringNumber_ {

> innerRadius = _value_;

> outerRadius = _value_;

> tiltAngle = _value_;

> theta_g = _value_;

> zOverlap = _value_;

}

##### Parameters :

  * **innerRadius** :
    * type : double
    * meaning : radius of the centers of the modules located in the inner part of the ring
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * **outerRadius** :
    * type : double
    * meaning : radius of the centers of the modules located in the outer part of the ring
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * **tiltAngle** :
    * type : double
    * meaning : tilt angle (same for all modules of the tilted ring)
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * **theta_g** :
    * type : double
    * meaning : angle of the line joining the module centers of an inner module and an outer module
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * **zOverlap** :
    * type : double
    * meaning : overlap in Z, seen from the Z axis
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : 1.0