<img src="https://img.shields.io/badge/STATUS-WORK IN PROGRESS FOR DOCUMENT-orange?style=flat-square">


This tutorial focus on LibreSBC configuration only. The example demonstrate for scenario of receiving inbound call from Twilio to your PBX via LibreSBC, the configuration for revert direction (outbound call from your PBX to Twilio) would be similar.

![example](https://user-images.githubusercontent.com/58973699/201487283-c626765c-e245-45bd-8be0-7f67e778f182.png)


## Environment
### Twilio
* SIP IP addresses
* RTP IP addresses
* Codec:
* Numbering Plan: E164+  ;eg: +6566123456 (send out)

### PBX
* SIP IP address: 10.10.10.20
* RTP IP address: 10.10.10.20
* Codec: G711A, G711U
* Numbering Plan: E164 ;eg: 6566123456 (expect to receive)

### LibreSBC
* Eth1: 172.17.17.2 (1-to-1 NAT with WAN IP 1.2.3.4)
* Eth2: 10.10.10.10

## Configuration Step:
The configuration should follow the procedure on this [page](https://github.com/hnimminh/libresbc/wiki/Configuration)
* Node
* Net Alias
* SIP Profile
* Media Class
* Capacity Class
* Translation Class
* Gateway
* Outbound Interconnection
* Routing 
* Inbound Interconnection



