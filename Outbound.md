<img src="https://img.shields.io/badge/STATUS-DONE-blue?style=flat-square">

## Introduce
* What is interconnection: [[Interconnection]]

**Outbound Interconnection** indicate the policies in caller, media, interoperability, rate limiting, load balancing algorithm, etc for outbound direction

## Setting
<img src="https://img.shields.io/badge/API-/libreapi/interconnection/outbound-BLUE?style=for-the-badge&logo=Safari">

Consider any setting that you want to add, following is the configuration parameters:

Parameter    | Category           | Description                     
:---         |:---                |:---                             
name         |`string` `required` | The name of gateway (unique)    
desc         |`string` | Description 
sipprofile |`string` `required`|a sip profile nameid that interconnection engage to
distribution|`enum` `required`| The dispatcher algorithm to selects a destination from addresses set.<br><br>`weight_based`: distributes calls to gateways in a weighted round-robin fashion <br/>`round_robin`: like `weight_based` with fixed value of weight to all gateways as `1` <br/>   `hash_callid`: _reserved for future use_ <br/> `hash_src_ip`: _reserved for future use_ <br/> `hash_destination_number`: _reserved for future use_
gateways|`list` `required`|gateway list used for this interconnection
rtpaddrs|`string` |a set of IPv4 Network that use for RTP
media_class|`string` `required`|nameid of media class
capacity_class|`list` `required`|list nameid of capacity class
translation_classes|`list` `required`|list nameid of translation class
manipulation_classes|`list` `required`|list nameid of manipulation class
privacy|`list` `required`| Privacy Header <br>`auto`: pass the privacy header from inbound leg to outbound leg <br> `none`: remove the privacy header <br>`screen`: add screen tag to privacy header <br> `name`: request to hide name <br> `number` request to hide number <br> <br> more detail can refer [rfc3325](https://www.rfc-editor.org/rfc/rfc3325)
cid_type|`enum`|caller-id in header: <br>`rpid`: Remote-Party-ID, <br>`pid`: P-Asserted-Identity , <br>`none`: From Header
nodes|`list`|a set of node member that interconnection engage to
enable|`bool`|enable/disable this interconnection

**Gateway Map**

Parameter    | Category           | Description                     
:---         |:---                |:---                             
name         |`string` `required` | gateway name    
weight       |`int` `required`| weight value (1-100) use for distribution 

---
**`distribution` example**

```json
{
  "distribution": "weight_based",
  "gateways": [
    {
      "name": "gw1",
      "weight": 8
    },
    {
      "name": "gw2",
      "weight": 1
    },
    {
      "name": "gw3",
      "weight": 1
    }
  ]
}
```
For every 10 calls, 8 calls will be send to **gw1**, 1 call send to **gw2**, 1 call send to **gw3**

