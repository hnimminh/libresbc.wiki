## Overview

LibreSBC provided a powerful built-in routing engine which allows to selects an destination entities (outbound interconnection) for an inbound call based on one/multiple session criteria/variable. The Routing Engine can serve for most of use case in real life include:

* Inbound Classify
* Block Traffic
* Jumping routing plan
* Diversity routing criteria with engine variable
* Various Matching type: Longest matching prefix, Exactly match, Comparing 
* Load Distribution: Fail-over, Load Balancing, Percentage Load
* Flexible by Manipulate/Translation
 

## Routing Table


<table>
  <thead>
    <tr>
      <th>Stage</th>
      <th>Direct Products</th>
      <th>ATP Yields</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2"> Glycolysis</td>
      <td colspan="2">2 ATP</td>
    </tr>
    <tr>
      <td>2 NADH</td>
      <td>3–5 ATP</td>
    </tr>
    <tr>
      <td>Pyruvaye oxidation</td>
      <td>2 NADH</td>
      <td>5 ATP</td>
    </tr>
    <tr>
      <td rowspan="3">Citric acid cycle</td>
      <td colspan="2">2 ATP</td>
    </tr>
    <tr>
      <td>6 NADH</td>
      <td>15 ATP</td>
    </tr>
    <tr>
    <td>2 FADH2</td>
      <td>3 ATP</td>
    </tr>
    <tr>
      <td colspan="3">30–32 ATP</td>
    </tr>
  </tbody>
</table>

* name
* action
* variable
* routes
  * primary
  * secondary
  * load


## Routing Record
* table
* match
* value
* action
* routes
  * primary
  * secondary
  * load