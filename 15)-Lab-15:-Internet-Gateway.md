# 🌐 Gateways in OCI
A gateway is a network component that connects your Virtual Cloud Network (VCN) to another network. It acts as an entry/exit point for traffic between networks.

## Types of Gateways in OCI:
- Internet Gateway (IGW): Connects VCN to the internet.
- NAT Gateway: Allows private subnet instances to initiate outbound connections to the internet (no inbound).
- Service Gateway: Connects VCN to Oracle services (e.g., Object Storage) without using the internet.
- Dynamic Routing Gateway (DRG): Connects VCN to on-premises networks via VPN or FastConnect.
- Local Peering Gateway (LPG): Connects two VCNs in the same region.

🌍 Internet Gateway in Detail
- Purpose: Provides direct internet access for resources in a VCN.
- Requirements:
- Resources must be in a public subnet.
- Must have public IP addresses.
- Route table must include a rule pointing to the Internet Gateway.
- Security lists or Network Security Groups (NSGs) must allow the desired traffic.
- Traffic: Supports both egress (outbound) and ingress (inbound) connections.
- Best Practice: Use Internet Gateway only for workloads that need public exposure (e.g., web servers). Keep sensitive workloads in private subnets with NAT or Service Gateways.

## Steps to Create Internet Gateway

1. Click on Burger Menu.


<img width="1915" height="816" alt="image" src="https://github.com/user-attachments/assets/4fe21d62-3bde-42c0-ae95-e173d12584ea" />


2. Click on Networking. Select the Hub/Network compartment. Click on VCN.


<img width="1919" height="844" alt="image" src="https://github.com/user-attachments/assets/3c679f35-83b9-49d5-85d9-8809a7d22fac" />

<img width="1919" height="856" alt="image" src="https://github.com/user-attachments/assets/8cb12303-dc62-42da-921f-598627384c0e" />


3. Click on Gateways. Click on "Create Internet Gateway"


<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/d33e715a-d505-40f8-9ca3-207c300e3a6c" />

<img width="1891" height="857" alt="image" src="https://github.com/user-attachments/assets/d252d52c-4a5f-48d1-b6c3-b2cb05f92a67" />


4. Enter name of Gateway. click on "Create Internet Gateway". Gateway will be created.


<img width="1916" height="868" alt="image" src="https://github.com/user-attachments/assets/e1fbc585-af74-4c4a-b98b-6f05fd671d6f" />

<img width="1919" height="864" alt="image" src="https://github.com/user-attachments/assets/1014a725-44da-4352-9c48-614297fe6955" />


<!--
📊 Example Architecture
Here’s a typical setup:
- Public Subnet: Web servers with public IPs → Internet Gateway for inbound/outbound traffic.
- Private Subnet: Application/database servers → NAT Gateway for outbound traffic only.
- Service Gateway: Private subnet instances accessing Object Storage securely without internet exposure. 

-->
