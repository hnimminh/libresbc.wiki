## Overview

LibreSBC provided a powerful built-in routing engine which allows to selects an destination entities (outbound interconnection) for an inbound call based on one/multiple session criteria/variable. The Routing Engine can serve for most of use case in real life include:

* Inbound Classify
* Block Traffic
* Jumping routing plan
* Diversity routing criteria with engine variable
* Various Matching type: Longest matching prefix, Exactly match, Comparing 
* Load Distribution: Fail-over, Load Balancing, Percentage Load
* Flexible by Manipulate/Translation
 
![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) `#f03c15`

## Routing Table

<table>
<thead>
<tr>
<th align="right">Stage</th>
<th align="right">Direct Products</th>
<th align="right">ATP Yields</th>
</tr>
</thead>
<tbody>
<tr>
<td align="right" rowspan="2">Glycolysis</td>
<td align="right" colspan="2">2 ATP</td>
</tr>
<tr>
<td align="right">2 NADH</td>
<td align="right">3–5 ATP</td>
</tr>
<tr>
<td align="right">Pyruvaye oxidation</td>
<td align="right">2 NADH</td>
<td align="right">5 ATP</td>
</tr>
<tr>
<td align="right" rowspan="3">Citric acid cycle</td>
<td align="right" colspan="2">2 ATP</td>
</tr>
<tr>
<td align="right">6 NADH</td>
<td align="right">15 ATP</td>
</tr>
<tr>
<td align="right">2 FADH2</td>
<td align="right">3 ATP</td>
</tr>
<tr>
<td align="right" colspan="3">30–32 ATP</td>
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