<img src="https://img.shields.io/badge/STATUS-WORK IN PROGRESS-orange?style=flat-square">

<br/>
LibreSBC is completed solution with modular design of Session Border Controller. The design allows LibreSBC to be extended and adapted flexibly real life functions without requiring massive efforts. Before diving into detailed configuration, this page will outline all mandatory configuration steps in order to properly configure LibreSBC. The following graph show the work flow for system configuration. 

<br/><br/>
<p align="center"> <img width="900" src="https://user-images.githubusercontent.com/58973699/126864932-85807ca6-2ea7-4d5e-86b4-c1750112b54a.png"></p>

<br/>


Network Planning
* Draw out a network diagram
* Identify IP networking scenario for SBC
* Is SBC straddling two networks
* Is SBC behind a router
Identify SIP signaling  ip addresses
* Is SBC going to have private or public IP address
* Identify RTP media  ip address
* How many media  ip  addresses can you have?
* Is the   RTP media ip address going to be same or different than  SIP the signaling  ip address

Identify SBC scenario type
* Carrier or Network Core
* Providing SIP Trunks to customers
* Hosted PBX provider
* Enterprise
  * IP PBX that requires remote user support
  * IP PBX that requires SIP Trunking support
  * IP PBX that requires both remote user and SIP trunking.
  * SIP Signaling Configuration
        * How many SIP profiles do you need?
  * RTP Media Configuration
        * What codecs are going to be used?
        * Which Media profiles will be attached to SIP Profiles
  * Security Considerations
Any special security considerations?
Is authentication enabled on the PBX behind the SBC?

Network Configuration
Regardless of the type of SBC deployment you choose, you first must configure the signaling interfaces and media interface network information.
* SBC Signaling Interface Configuration
* SBC Media Interfaces

SBC Configuration Options
SBC Configuration depends on the above Network Planning Scenario.
* SIP Trunking
* Access (Remote User or Upper Registration)
* Combined
         