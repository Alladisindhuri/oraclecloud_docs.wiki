# Reserved IP CIDR in any Subnet 
## Overview

When a subnet is created using a CIDR block, not all IP addresses within that range are available for workloads. Cloud providers automatically reserve some IP addresses for internal networking functions.

This behavior is consistent across major cloud platforms such as Oracle Cloud Infrastructure, Microsoft Azure, and Google Cloud Platform.

Understanding reserved IPs is important when planning subnet sizes during infrastructure deployment or migration projects.

## What Is CIDR in a Subnet?

CIDR (Classless Inter-Domain Routing) defines the IP address range allocated to a subnet.

Example: 192.168.1.0/24
This subnet provides:

Total IP addresses: 256

Address range: 192.168.1.0 – 192.168.1.255

However, not all addresses can be assigned to resources.

## Reserved IP Addresses in a Subnet

Cloud providers typically reserve five IP addresses per subnet.

Common Reserved Addresses

<img width="494" height="181" alt="image" src="https://github.com/user-attachments/assets/97b7e67a-faed-4961-95c1-d49d4c52bc60" />

These addresses cannot be assigned to virtual machines or services.

Example Address Usage

Subnet: 192.168.1.0/24

<img width="479" height="193" alt="image" src="https://github.com/user-attachments/assets/1ed23774-ab84-45fc-8128-7342c96ebb7b" />

Usable IP Range
192.168.1.4 – 192.168.1.254

Available IP Calculation
Total IPs – Reserved IPs = Usable IPs
256 – 5 = 251 usable IPs

## Why IP Addresses Are Reserved

Reserved addresses are used internally by the cloud platform for:

* Network routing

* Gateway connectivity

* Platform-managed networking services

* Broadcast and control traffic

These functions ensure reliable network operation.

## Impact on Network Design and Migration

When designing or migrating infrastructure:

* Always calculate usable IP addresses.

* Include future growth requirements.

* Avoid subnet exhaustion.

* Plan larger CIDR blocks if scaling is expected.

Example:
If 200 servers are needed, the subnet must support: 200 servers + reserved IPs + future expansion

### Best Practice Recommendation

Always allocate subnets with sufficient spare capacity rather than minimal sizing. Expanding a subnet later usually requires migration and downtime.
