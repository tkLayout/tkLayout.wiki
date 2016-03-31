There is now the possibility, within tkLayout, to generate tilted layers whose modules are automatically placed.  
On that purpose, several geometrical constraints can be defined as input, in the cfg files.  
After computation, the resulting geometry can be found on tkLayout website, on the geometry tab. The plots and table 'tilted layer with automatic placement : additional info' are notably of interest.

The bool **isTilted** specifies whether a layer is tilted or not. By default, **isTilted** is _false_.  
If **isTilted** is set to _true_, the layer is tilted. The user has to set a value to the bool **isTiltedAuto**, to define whether the tilted layer has an automatic modules placement or not.  
* If **isTiltedAuto** is set to _false_, the placement of modules within a tilted layer is not automatic. Positions and tilt angles values should be manualy set in the csv file : tkLayout/geometries/CMS_Phase2/OuterTracker/Tilted/short_layeri.csv  
* If **isTiltedAuto** is set to _true_, the placement of modules within a tilted layer is automatic.

Below is a summary of all the geometry parameters, to be defined in the cfg files, that play a role in the construction of an automatic tilted layer.


### _Layer_ block

It should look more or less like this:

Layer _layernumber_ {

> isTilted = _value_;

> isTiltedAuto = _value_;

> numModulesFlat = _value_;

> numModulesTilted = _value_;

> numRods = _value_;

}

##### Parameters :

  * isTilted :
    * type : bool
    * meaning : is the layer tilted ?
    * mandatory : no
    * default value : false

  * isTiltedAuto :
    * type : bool
    * meaning : will the tilted layer use an automatic modules placement ?
    * mandatory : yes (if isTilted = true)
    * default value : none

  * numModulesFlat :
    * type : int
    * meaning : number of modules in the flat part of the tilted layer (for one rod)
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * numModulesTilted :
    * type : int
    * meaning : number of modules in the tilted part of the tilted layer (for one rod)
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * numRods :
    * type : int
    * meaning : number of rods within the tilted layer
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none



### _Ring_ block

It should look more or less like this:

Ring _ringnumber_ {

> innerRadius = _value_;

> outerRadius = _value_;

> tiltAngle = _value_;

> theta_g = _value_;

> zOverlap = _value_;

}

##### Parameters :

  * isTilted :
    * type : bool
    * meaning : is the layer tilted ?
    * mandatory : no
    * default value : false

  * isTiltedAuto :
    * type : bool
    * meaning : will the tilted layer use an automatic modules placement ?
    * mandatory : yes (if isTilted = true)
    * default value : none

  * numModulesFlat :
    * type : int
    * meaning : number of modules in the flat part of the tilted layer (for one rod)
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * numModulesTilted :
    * type : int
    * meaning : number of modules in the tilted part of the tilted layer (for one rod)
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none

  * numRods :
    * type : int
    * meaning : number of rods within the tilted layer
    * mandatory : yes (if isTilted = true and isTiltedAuto = true)
    * default value : none
