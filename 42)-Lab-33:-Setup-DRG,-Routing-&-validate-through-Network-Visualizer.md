## Objective

To implement a scalable, secure, and centralized network architecture in Oracle Cloud Infrastructure (OCI) using a Hub-and-Spoke model, enabling controlled communication between multiple VCNs and on-premises networks by using a Dynamic Routing Gateway (DRG).

## DRG in OCI
A Dynamic Routing Gateway (DRG) is a virtual router in OCI that provides a single point of connectivity between:

* Multiple Virtual Cloud Networks (VCNs)

* On-premises networks (via IPSec VPN or FastConnect)

* Shared services VCNs

The DRG acts as the core routing component in enterprise OCI network architectures.

## Why DRG is Required

### Without a DRG:

* VCNs are isolated

* Spoke VCNs cannot communicate with:

* Other spokes

* Hub VCN

* On-premises network

* VCN peering would be required for each connection, creating a complex mesh topology

### With a DRG:

* Centralized routing is achieved

* Traffic inspection and security policies can be enforced in the Hub

* The architecture scales easily by attaching new VCNs

Role of DRG in Hub-and-Spoke Architecture

* Hub VCN: Central services (firewall, NAT, DNS, Bastion)

* Spoke VCNs: Application workloads

* DRG: Routes traffic between hub, spokes, and on-premises networks

* All traffic between spokes

## Steps to Establish Connectivity Using DRG

### Step 1: Create a Dynamic Routing Gateway (DRG)

* Navigate to OCI Console → Networking → Dynamic Routing Gateways

* Click Create Dynamic Routing Gateway

* Enter: Name (example: hub-drg), Compartment. Click Create.

### Step 2: Attach the Hub VCN to the DRG

* Open the created DRG

* Click Create DRG Attachment

* Select: Attachment Type: VCN, VCN: Hub VCN

* Select a DRG Route Table (default or custom)

* Click Create

### Step 3: Attach Spoke VCNs to the DRG

Repeat for each Spoke VCN:

* DRG → Create DRG Attachment

* Attachment Type: VCN

* Select the Spoke VCN

* Associate with DRG Route Table

* Click Create

Creating DRG through Terraform:

Network Visualizer:

Before DRG

<img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/0aca0e9e-530d-4524-8a56-c4c39ee30f26" />
* In VS code create a drg file. Add rescource block to create DRG:

<img width="1202" height="244" alt="image" src="https://github.com/user-attachments/assets/6ac315d1-40c0-4981-9951-1d7d83dfae6a" />

After DRG Network visualizer:

<img width="1859" height="836" alt="image" src="https://github.com/user-attachments/assets/4ce222b4-9c4c-4213-8e07-7fdfbb64e7cb" />

* Now we need to add attachments to the DRG(Both HUB and Spoke attachemnts)

### Hub Network
* Go to Hub network. Click on Gateways

<img width="1876" height="856" alt="image" src="https://github.com/user-attachments/assets/09a331cd-6991-43d1-a2d3-38890540ca55" />

* Now DRG file add code for Hub attachment.

<img width="1110" height="370" alt="image" src="https://github.com/user-attachments/assets/3b56c986-5545-419d-82c5-4e542a39cd26" />

* Now DRG is attached to Hub Network VCN

<img width="1919" height="858" alt="image" src="https://github.com/user-attachments/assets/c068d8e2-8cc0-42a4-99b3-9aaf2cd10a56" />

* Network Visualizer after Hub_VCN_attachment

<img width="1891" height="845" alt="image" src="https://github.com/user-attachments/assets/3b0f98b1-09a1-4215-accb-16e4da0ec091" />

* Now add code for Spoke attachment in DRG file.

<img width="1343" height="644" alt="image" src="https://github.com/user-attachments/assets/9780e18c-db97-42ce-b15e-60b86581ce8b" />


* Now DRG is attached to Flip_VCN_attachment

<img width="1895" height="837" alt="image" src="https://github.com/user-attachments/assets/2b2a4410-3b05-4368-bb6d-350823c77c80" />

<img width="1916" height="866" alt="image" src="https://github.com/user-attachments/assets/0fb51378-d76b-47a4-a4b7-6684966406ce" />


Networking -> Customer connectivity-> Dyanmic Routing gateway

<img width="1893" height="873" alt="image" src="https://github.com/user-attachments/assets/43f9716c-d343-490e-8076-79d5700fa5c9" />

<img width="1919" height="749" alt="image" src="https://github.com/user-attachments/assets/1ac93b81-cf76-47d8-a785-a4e5f02fb0e5" />

