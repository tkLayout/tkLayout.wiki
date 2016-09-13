DetId schemas are used in CMSSW_8_1_X, and are presented at Erica's page : https://github.com/cms-sw/cmssw/blob/CMSSW_8_1_X/Geometry/TrackerNumberingBuilder/README.md  
Similarly, a DetId schema has been implemented in tkLayout for the entire Outer Tracker.  
DetIds in tkLayout are matching DetIds in CMSSW (CMSSW_8_1_X, Phase 2).

The relevant DetId schemas are reminded below.

NB : As a convention, the last 2 bits of a DetId are set to : 
- 0 in case of a module DetId;
- 1 in case of a lower sensor DetId;
- 2 in case of a upper sensor DetId;


## DetId schemes (CMSSW_8_1_X Phase 2)
* Subdetector 5 DetId Scheme (Phase 2 Outer Tracker Barrel)

<table>
  <tr>
    <td> <b> <center> Name </center> </b> </td>
    <td> <center> <b> Start bit </b> </center> </td>
    <td> <center> <b> Size (number of bits) </b> </center> </td>
    <td colspan="3"> <center> <b> Value </b> </center> </td>
  </tr>

  <tr>
    <td> Tracker </td>
    <td> 28 </td>
    <td> 4 </td>
    <td colspan="3"> always 1 </td>
  </tr>

  <tr>
    <td> OT Barrel </td>
    <td> 25 </td>
    <td> 3 </td>
    <td colspan="3"> always 5 (OT Barrel is identified by 205 [100] ≡ 5) </td>
  </tr>

  <tr>
    <td> <i> not used </i> </td>
    <td> 24 </td>
    <td> 1 </td>
    <td colspan="3"> always 0 </td>
  </tr>

  <tr>
    <td> Layer </td>
    <td> 20 </td>
    <td> 4 </td>
    <td colspan="3"> in increasing r, starting from 1 </td>
  </tr>

  <tr>
    <td> Category </td>
    <td> 18 </td>
    <td> 2 </td>
    <td> Tilted rings on Z- side = 1 </td>
    <td> Tilted rings on Z+ side = 2 </td>
    <td> Flat layer, or Flat part of a tilted layer = 3 </td>
  </tr>

  <tr>
    <td> Ring / Ladder </td>
    <td> 10 </td>
    <td> 8 </td>
    <td colspan="2"> in increasing rings' z, starting from 1 </td>
    <td> in increasing phi, starting from 1 (1 at phi = 0) </td>
  </tr>

  <tr>
    <td> Module </td>
    <td> 2 </td>
    <td> 8 </td>
    <td colspan="2"> in increasing phi, starting from 1 (1 at phi = 0) </td>
    <td> in increasing z </td>
  </tr>

 <tr>
    <td> Module type </td>
    <td> 0 </td>
    <td> 2 </td>
    <td colspan="3"> lower sensor : 1 (for example for PS module, P sensor), upper sensor : 2 (for example for PS module, S sensor), pair of sensors : 0 </td>
  </tr>
</table>

| Name | Start bit | Size (number of bits) | Value |||
|------|-----------|----|-----|-----|-----|
| Tracker | 28 | 4 |+ always 1|
| OT Barrel | 25 | 3 | always 5 (OT Barrel is identified by 205 [100] ≡ 5) |
| _not used_ | 24 | 1 | always 0 |
| Layer | 20 | 4 | in increasing r, starting from 1 |
| Category | 18| 2 | 1 : Tilted rings on Z- side | 2 : Tilted rings on Z+ side | 3 : Flat layer, or Flat part of a tilted layer |
| Ring / Ladder | 10 | 8 | Flat Layer : increasing phi, starting from 1 (phi=0). Tilted Layer : increasing ring's z, starting from 1 |
| Module | 2 | 0xFF | 8 | tobModule(id) | increasing phi (rings) or z(barrel) |
| Module type | 0 | 0x3 | 2 | tobLower(id) or tobUpper(id) | 1=lower in local s.o.r.(P sensor into PS), 2=upper in local s.o.r.(S sensor into PS), 0=pair |

* Subdetector 4 DetId Scheme (Phase 2 Outer Tracker Endcaps)

| Name | start bit | hex mask | bit size | `TrackerTopology` method | Notes |
|------|-----------|-----------|----|-----|----|
| subdetector part | 23 | 0x3 | 2 | tidSide(id) or side(id) | 1=-ve 2=+ve |
| _not used_ | 22 | 0x1 | 1 | | |
| Disk | 18 | 0xF | 4 | tidDisk(id) or side(id) | increasing abs(z) |
| _Ring_ | 12 | 0x3F | 6 | tidRing(id) | increasing r |
| Panel | 10 | 0x3 | 2 | _tidOrder(id)_ | always = 1 |
| Module | 2 | 0xFF | 8 | tidModule(id) | increasing phi |
| Module type | 0 | 0x3 | 2 | tidLower(id) or tidUpper(id) | 1=lower in local s.o.r.(P sensor into PS), 2=upper in local s.o.r.(S sensor into PS), 0=pair |



## **Great ! But HOW TO ... Get DetIds within tkLayout**

**1)** **Specify the DetId scheme names in the configuration files (at the Tracker hierarchy level)**.  
For example, in order to use the 2 schemes presently available for the Outer Tracker, please add :  
``` 
Tracker Outer {
  barrelDetIdScheme Phase2Subdetector5
  endcapDetIdScheme Phase2Subdetector4
}
```

**2)** Within tkLayout, **DetIds are then accessible in an intuitive way** : 
- for each DetectorModule m :  with **m->myDetId()**.
- for each Sensor s :  with **s->myDetId()**.

NB : Please check the 'Warning' tab on the website !! 
In case of problem, there might be useful information in there.
