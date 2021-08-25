<img src="https://img.shields.io/badge/STATUS-DONE-blue?style=flat-square">

Since the LibreSBC was designed for distributed system, the network configuration for member have to map address and member nodeid to resolving.  

## API Explain
<img src="https://img.shields.io/badge/API-/libreapi/base/netalias-BLUE?style=for-the-badge&logo=Safari">

Parameter    | Category           | Description                     
:---         |:---                |:---                             
name         |`string` `required` | The name of profile (unique)    
desc         |`string` | Description 
addresses |`list` |map of address and node id.

### Addresses Map
Parameter    | Category           | Description                     
:---         |:---                |:---                             
member       |`string` `required` |NodeID of member in cluster
listen       |`string` `required`| <ipv4> the listen interface 
advertise |`string` `required`|<ipv4> the advertising ip address


