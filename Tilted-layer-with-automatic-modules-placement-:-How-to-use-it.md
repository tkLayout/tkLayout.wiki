There is now the possibility, within tkLayout, to generate tilted layers whose modules are automatically placed.  
On that purpose, several geometrical constraints can be defined as input, in the cfg files.  
After computation, the resulting geometry can be found on tkLayout website, on the geometry tab. The plots and table 'tilted layer with automatic placement : additional info' are notably of interest.

The bool **isTilted** specifies whether a layer is tilted or not. By default, **isTilted** is _false_.  
If **isTilted** is set to _true_, the layer is tilted. The user has to set a value to the bool **isTiltedAuto**, to define whether the tilted layer has an automatic modules placement or not.  
* If **isTiltedAuto** is set to _false_, the placement of modules within a tilted layer is not automatic. Positions and tilt angles values should be manualy set in the csv file : tkLayout/geometries/CMS_Phase2/OuterTracker/Tilted/short_layeri.csv  
* If **isTiltedAuto** is set to _true_, the placement of modules within a tilted layer is automatic, and this new tkLayout feature is used.

Below is a summary of all the parameters that have to be specified for an automatic tilted layer. Is explained here their geometrical meaning, whether they are compulsary set or not, their default value if any.

### First method
When you have a reference or a pointer to a module you can access to the _MaterialObject_ calling:
```
module.materialObject();
```
When you have a reference to the _MaterialObject_ you can visit the objects of the hierarchy. A _MaterialObject_ contains a pointer to a _Materials_, a _Materials_ contain a vector of pointers to _Component_, a _Component_ contains a vector of pointers to other _Component_ (subcomponents) and a vector of pointers to _Element_. Summarizing:
  * materialObject (_MaterialObject_)
    * materials (_Materials`*`_)
      * components (_std::vector<const Component`*`>_)
        * components (_std::vector<const Component`*`>_)
        * materials (_std::vector<const Element`*`>_)
In the elements you can access to the properties defined in the configuration file doing:
```
element->componentName();
element->elementName();
element->quantity();
...
```
**please note** that if _service() == true_ means that the material is not of the module but is a service that exit from the module.

If you want the quantity in grams, not the one defined in the configuration file, you can call:
```
element->quantityInGrams(module);
```
The function need a reference to the module for knowing the dimension of the length or the area for converting the unit of measure.

**note that** the scaling is not took into account by the previous function, if you want the total quantity in grams and already scaled, call:
```
element->totalGrams(module)
```

### Second method
You can call the function of _DetectorModule_ (or also of the _MaterialObject_):
```
module.getLocalElements();
```
The returned value is of type _ElementsVector_ and is a vector of Elements defined in this way:
```
typedef std::vector<const MaterialObject::Element*> ElementsVector;
```
The vector is populated only with pointers to elements that are not services, or rather the locals elements of the module.

As already said in the previous section, in the elements you can access to the properties:
```
element->componentName();
element->elementName();
element->quantity();
...
```
and call the functions:
```
element->quantityInGrams(module);
element->totalGrams(module)
```