DetId schemas are used in CMSSW_8_1_X, and are presented at Erica's page : https://github.com/cms-sw/cmssw/blob/CMSSW_8_1_X/Geometry/TrackerNumberingBuilder/README.md  
Similarly, a DetId schema has been implemented in tkLayout for the entire Outer Tracker.  
DetIds in tkLayout are matching DetIds in CMSSW (CMSSW_8_1_X, Phase 2).

The relevant DetId schemas are reminded below : 
- Outer Tracker Barrel :  schema for Phase 2 Subdetector 5 in CMSSW_8_1_X.
- Outer Tracker Endcaps :  schema for Phase 2 Subdetector 4 in CMSSW_8_1_X.

NB : As a convention, the last 2 bits of a DetId are set to : 
- 0 in case of a module DetId;
- 1 in case of a lower sensor DetId;
- 2 in case of a upper sensor DetId;


### **HOW TO ... Get DetIds within tkLayout**

1) tkLayout's users need to specify the DetId scheme names in the configuration files (at the Tracker hierarchy level).  
For example, to use the 2 schemes presently available for the Outer Tracker, one needs to specify :  
``` 
_Tracker Outer {
  barrelDetIdScheme Phase2Subdetector5
  endcapDetIdScheme Phase2Subdetector4
}_
```

2) Within tkLayout, DetIds are then accessible in an intuitive way : 
- for each DetectorModule m :  with m->myDetId().
- for each Sensor s :  with s->myDetId().

NB : Each time you are generating DetIds with tkLayout, please check the warning tab on the website.
In case of problem, there might be useful information in there !
