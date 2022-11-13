<img src="https://img.shields.io/badge/STATUS-WORK IN PROGRESS FOR DOCUMENT-orange?style=flat-square">


This tutorial focus on LibreSBC configuration only. The example demonstrate for scenario of receiving inbound call from Twilio to your PBX via LibreSBC, the configuration for revert direction (outbound call from your PBX to Twilio) would be similar.

![example](https://user-images.githubusercontent.com/58973699/201487283-c626765c-e245-45bd-8be0-7f67e778f182.png)


## Environment
### Twilio
* SIP IP addresses
  * 54.172.60.0/30
  * 54.244.51.0/30
  * 54.171.127.192/30
  * 35.156.191.128/30
  * 54.65.63.192/30
  * 54.169.127.128/30
  * 54.252.254.64/30
  * 177.71.206.192/30

* RTP IP addresses
  * 54.172.60.0/23
  * 34.203.250.0/23
  * 54.244.51.0/24
  * 54.171.127.192/26
  * 52.215.127.0/24
  * 35.156.191.128/25 
  * 3.122.181.0/24
  * 54.65.63.192/26
  * 3.112.80.0/24
  * 54.169.127.128/26
  * 3.1.77.0/24
  * 54.252.254.64/26
  * 3.104.90.0/24
  * 177.71.206.192/26
  * 18.228.249.0/24

* Codec: When Twilio directs incoming traffic from the PSTN to your communications infrastructure, it will send PCMU and PCMA in the following order in the SDP parameter.
  * PCMU
  * PCMA

* Numbering Plan: E164+  ;eg: +6566123456 (send out)

### PBX
* SIP IP address: 10.10.10.20
* RTP IP address: 10.10.10.20
* Codec:
  * PCMU
  * PCMA
* Numbering Plan: E164 ;eg: 6566123456 (expect to receive)

### LibreSBC
* Eth1: 172.17.17.2 (1-to-1 NAT with WAN IP 1.2.3.4)
* Eth2: 10.10.10.10

## Configuration Step:
The configuration should follow the procedure on this [page](https://github.com/hnimminh/libresbc/wiki/Configuration)
### Node
```
{
  "name": "libresbc",
  "members": [
    "devsbc"
  ],
  "rtp_start_port": 10000,
  "rtp_end_port": 30000,
  "max_calls_per_second": 100,
  "max_concurrent_calls": 3000
}
```

### Net Alias
* Network Alias for connect to public network (WAN)
```
{
  "name": "public",
  "desc": "public facing",
  "addresses": [
    {
      "member": "devsbc",
      "listen": "172.17.17.2",
      "advertise": "1.2.3.4"
    }
  ]
}
```

* Network Alias for connect to private network (WAN)
```
{
  "name": "private",
  "desc": "private facing",
  "addresses": [
    {
      "member": "devsbc",
      "listen": "10.10.10.10",
      "advertise": "10.10.10.10"
    }
  ]
}
```

### SIP Profile





* Media Class
* Capacity Class
* Translation Class
* Gateway
* Outbound Interconnection
* Routing 
* Inbound Interconnection



