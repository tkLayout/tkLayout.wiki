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
    <td> Category </td>
    <td> 25 </td>
    <td> 3 </td>
    <td> DUT(s) Container: <br> 2 </td>
    <td> Telescope Arm, <br> (-Z) end: <br> 1 </td>
    <td> Telescope Arm, <br> (+Z) end: <br> 3 </td>
  </tr>

  <tr>
    <td> DUT or Telescope Plane </td>
    <td> 4 </td>
    <td> 21 </td>
    <td> from 1 to the number of DUTs <br> (sorted in |Z|) </td>
    <td colspan="2"> Planes within a Telescope Arm: <br> from 1 to 4 <br> (sorted in |Z|) </td>
  </tr>

  <tr>
    <td> Module </td>
    <td> 2 </td>
    <td> 2 </td>
    <td> always 1 </td>
    <td colspan="2"> Modules within a Telescope Plane: <br> from 1 to 2 <br> (sorted in |Z|) </td>
  </tr>

  <tr>
    <td> Sensor </td>
    <td> 0 </td>
    <td> 2 </td>
    <td colspan="1"> <li> inner sensor (for example, P sensor in PS module, ): 1 </li> <li> outer sensor (for example, S sensor in PS module): 2 </li> </td>
    <td colspan="2"> always 0 </td>
  </tr>
</table>