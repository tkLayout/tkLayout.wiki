<table>
  <tr>
    <td> <b> Name </b> </td>
    <td> <b> Start bit </b> </td>
    <td> <b> Size <br> (number of bits) </b> </td>
    <td colspan="3"> <b> Value </b> </td>
  </tr>

  <tr>
    <td> Telescope </td>
    <td> 28 </td>
    <td> 4 </td>
    <td colspan="3"> always 8 </td>
  </tr>

  <tr>
    <td> DUT(s) Container or Arm </td>
    <td> 25 </td>
    <td> 3 </td>
    <td> Arm on (-Z) end: <br> 1 </td>
    <td> DUT(s) Container: <br> 2 </td>
    <td> Arm on (+Z) end: <br> 3 </td>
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
    <td colspan="3"> <li> lower sensor (for example for PS module, P sensor): 1 </li> <li> upper sensor (for example for PS module, S sensor): 2 </li> <li> pair of sensors: 0 </li> </td>
  </tr>
</table>