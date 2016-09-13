DetId schemas used in CMSSW_8_1_X are presented at Erica's page : https://github.com/cms-sw/cmssw/blob/CMSSW_8_1_X/Geometry/TrackerNumberingBuilder/README.md  
Similarly, a DetId schema has been implemented in tkLayout for the entire Outer Tracker.  
DetIds in tkLayout are matching DetIds in CMSSW (CMSSW_8_1_X, Phase 2).

The relevant DetId schemas are reminded below.


## DetId schemes (CMSSW_8_1_X Phase 2)
* Subdetector 5 DetId Scheme (Phase 2 Outer Tracker Barrel)

<table>
  <tr>
    <td> <b> Name </b> </td>
    <td> <b> Start bit </b> </td>
    <td> <b> Size (number of bits) </b> </td>
    <td colspan="3"> <b> Value </b> </td>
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
    <td colspan="3"> always 5 <br> (OT Barrel is identified by 205 [100] ≡ 5) </td>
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
    <td> Tilted rings on Z- side: <br> 1 </td>
    <td> Tilted rings on Z+ side: <br> 2 </td>
    <td> Flat layer, or Flat part of a tilted layer: <br> 3 </td>
  </tr>

  <tr>
    <td> Ring / Rod </td>
    <td> 10 </td>
    <td> 8 </td>
    <td colspan="2"> in increasing rings' average z, starting from 1 </td>
    <td> in increasing rods' phi, starting from 1 <br> (1 for the smallest phi > 0) </td>
  </tr>

  <tr>
    <td> Module </td>
    <td> 2 </td>
    <td> 8 </td>
    <td colspan="2"> in increasing phi, starting from 1 <br> (1 for the smallest phi > 0) </td>
    <td> in increasing z, starting from 1 </td>
  </tr>

  <tr>
    <td> Module type </td>
    <td> 0 </td>
    <td> 2 </td>
    <td colspan="3"> lower sensor: 1 (for example for PS module, P sensor) <br> upper sensor: 2 (for example for PS module, S sensor) <br> pair of sensors: 0 </td>
  </tr>
</table>




* Subdetector 4 DetId Scheme (Phase 2 Outer Tracker Endcaps)

<table>
  <tr>
    <td> <b> Name </b> </td>
    <td> <b> Start bit </b> </td>
    <td> <b> Size (number of bits) </b> </td>
    <td> <b> Value </b> </td>
  </tr>

  <tr>
    <td> Tracker </td>
    <td> 28 </td>
    <td> 4 </td>
    <td> always 1 </td>
  </tr>

  <tr>
    <td> OT Endcaps </td>
    <td> 25 </td>
    <td> 3 </td>
    <td> always 4 <br> (OT Endcaps is identified by 204 [100] ≡ 4) </td>
  </tr>

  <tr>
    <td> Z side </td>
    <td> 23 </td>
    <td> 2 </td>
    <td> Z- side : 1, Z+ side : 2 </td>
  </tr>

  <tr>
    <td> <i> not used </i> </td>
    <td> 22 </td>
    <td> 1 </td>
    <td> always 0 </td>
  </tr>

  <tr>
    <td> Disk </td>
    <td> 18 </td>
    <td> 4 </td>
    <td> in increasing abs(z), starting from 1 </td>
  </tr>

  <tr>
    <td> Ring </td>
    <td> 12 </td>
    <td> 6 </td>
    <td> in increasing r, starting from 1 </td>
  </tr>

  <tr>
    <td> <i> not used (ex-Panel) </i> </td>
    <td> 10 </td>
    <td> 2 </td>
    <td> always 1 </td>
  </tr>

  <tr>
    <td> Module </td>
    <td> 2 </td>
    <td> 8 </td>
    <td> in increasing phi, starting from 1 (1 for the smallest phi > 0) </td>
  </tr>

  <tr>
    <td> Module type </td>
    <td> 0 </td>
    <td> 2 </td>
    <td> lower sensor: 1 (for example for PS module, P sensor) <br> upper sensor: 2 (for example for PS module, S sensor) <br> pair of sensors: 0 </td>
  </tr>
</table>

| Name | Start bit | Size (number of bits) | Value |
|------|-----------|-----------|----|
| Tracker | 28 | 4 | always 1 |
| OT Endcaps | 25 | 3 | always 4 (OT Endcaps is identified by 204 [100] ≡ 4) |
| Z side | 23 | 2 | Z- side : 1, Z+ side : 2 |
| _not used_ | 22 | 1 | always 0 |
| Disk | 18 | 4 | in increasing abs(z), starting from 1 |
| Ring | 12 | 6 | in increasing r, starting from 1 |
| _not used (ex-Panel)_ | 10 | 2 | always 1 |
| Module | 2 | 8 | in increasing phi, starting from 1 (1 for the smallest phi > 0) |
| Module type | 0 | 2 | lower sensor : 1 (for example for PS module, P sensor), upper sensor : 2 (for example for PS module, S sensor), pair of sensors : 0 |



## **Great ! But HOW TO ... Get DetIds with tkLayout**

**1)** **Specify the DetId scheme names in the configuration files (at the Tracker hierarchy level)**.  
For example, in order to use the 2 schemes presently available for the Outer Tracker, please add :  
``` 
Tracker Outer {
  barrelDetIdScheme Phase2Subdetector5
  endcapDetIdScheme Phase2Subdetector4
}
```
These are the 2 DetId schemes presented above.

**2) Within tkLayout, DetIds are then accessible in an intuitive way** : 
- for each DetectorModule m :  with **m->myDetId()**.
- for each Sensor s :  with **s->myDetId()**.

NB : Please check the 'Warning' tab on the website !! 
In case of problem, there might be useful information in there.
