# Routes in OCI
In Oracle Cloud Infrastructure (OCI), a route table defines how traffic is directed out of a subnet in a Virtual Cloud Network (VCN). Each route rule specifies a destination CIDR block and a target (next hop), such as an Internet Gateway, NAT Gateway, Service Gateway, or Dynamic Routing Gateway.

## 🔍 Key Concepts of Route Tables in OCI

1. Purpose: Route tables control how packets leave a subnet and reach destinations outside it.

2. Default Behavior:

- Each VCN has a default route table.
- By default, traffic inside the VCN (between subnets) is automatically routed without explicit rules.
3. Association:
- Each subnet must be associated with a single route table.
- You can assign custom route tables when creating a subnet or later.
4. Route Rules:
- Each rule has two parts:
- Destination CIDR block (e.g., 0.0.0.0/0 for all internet traffic).
- Target (next hop) such as Internet Gateway, NAT Gateway, Service Gateway, DRG, or private IP.

<!--
🛠️ Common Route Table Configurations
- Public Subnet (Internet Access):
- Destination: 0.0.0.0/0
- Target: Internet Gateway
- Allows inbound/outbound internet traffic for resources with public IPs.
- Private Subnet (Outbound Only):
- Destination: 0.0.0.0/0
- Target: NAT Gateway
- Enables outbound internet traffic without exposing resources to inbound connections.
- Accessing Oracle Services Privately:
- Destination: Service CIDR (e.g., Object Storage)
- Target: Service Gateway
- Ensures traffic stays within Oracle’s backbone, not the public internet.
- Hybrid Connectivity (On-Premises):
- Destination: On-premises CIDR (e.g., 10.10.0.0/16)
- Target: Dynamic Routing Gateway (DRG)
- Supports VPN or FastConnect integration.
-->

## ⚠️ Risks & Best Practices
- Risk: Misconfigured route tables can expose private resources to the internet.
- Risk: Overlapping CIDR rules may cause routing conflicts.
- Best Practices:
- Use least privilege routing—only allow required destinations.
- Pair route tables with security lists/NSGs for layered protection.
- Document route rules clearly for governance and troubleshooting.
- For complex setups, use custom route tables per subnet to isolate traffic flows.

## Steps to Create Route Table and add Route Rules

1. Click on Burger Menu.


<img width="1915" height="816" alt="image" src="https://github.com/user-attachments/assets/4fe21d62-3bde-42c0-ae95-e173d12584ea" />


2. Click on Networking. Select the Hub/Network compartment. Click on VCN.


<img width="1919" height="844" alt="image" src="https://github.com/user-attachments/assets/3c679f35-83b9-49d5-85d9-8809a7d22fac" />

<img width="1919" height="856" alt="image" src="https://github.com/user-attachments/assets/8cb12303-dc62-42da-921f-598627384c0e" />


3. Click on Routing.


<img width="1919" height="667" alt="image" src="https://github.com/user-attachments/assets/a4abcda7-357a-43be-87fd-54bd969690f3" />


4. Click on "Create Route Table". Give name of the route Table. Click on "Create". 


<img width="1909" height="870" alt="image" src="https://github.com/user-attachments/assets/9481ba24-9007-4c82-90eb-137ea6399372" />


5. Route Table is created.


<img width="1918" height="836" alt="image" src="https://github.com/user-attachments/assets/e0a4f282-d49f-433a-a668-eb8358545482" />


6.Click on the Route Table.


<img width="1916" height="734" alt="image" src="https://github.com/user-attachments/assets/1aa4e349-1d8f-4969-a1f3-a7e053edfb04" />


7. Click on Route Rules. Click on "Add Route Rules".

 
<img width="1919" height="665" alt="image" src="https://github.com/user-attachments/assets/f4794db4-f947-4fc5-8c51-9081e19af85b" />


8. Select "Internet Gateway" in Route Rule, Enter Destination CIDR Block(0.0.0.0/0 since desctination will be any), Target Internet Gateway Compartment, Target Internet Gateway, Description.


<img width="1914" height="823" alt="image" src="https://github.com/user-attachments/assets/2fa901c7-1243-47dd-ac3f-1f95442fb6af" />


9. Click on "Add Route Rule".


<img width="1906" height="812" alt="image" src="https://github.com/user-attachments/assets/c1fd72d3-4f37-49e4-a493-5aedec44e811" />


## Steps to add Route Table to Subnet

1. Click on Burger Menu.


<img width="1915" height="816" alt="image" src="https://github.com/user-attachments/assets/4fe21d62-3bde-42c0-ae95-e173d12584ea" />


2. Click on Networking. Select the Hub/Network compartment. Click on VCN.


<img width="1919" height="844" alt="image" src="https://github.com/user-attachments/assets/3c679f35-83b9-49d5-85d9-8809a7d22fac" />

<img width="1919" height="856" alt="image" src="https://github.com/user-attachments/assets/8cb12303-dc62-42da-921f-598627384c0e" />


3. Click on Subnets. Click on Public Subnet to open it. Click on Actions.


<img width="1918" height="828" alt="image" src="https://github.com/user-attachments/assets/4ca46dad-1a7f-49c1-9f1e-141ead382b6f" />

<img width="1907" height="873" alt="image" src="https://github.com/user-attachments/assets/58a1fd5c-e2d1-4220-abf7-487447222a2a" />


4. Click on Edit. Select Hub-Network in "route Table Compartment & Hub-Public-Subnet-RT in "Route Table". click on Save changes.


<img width="1918" height="840" alt="image" src="https://github.com/user-attachments/assets/f335f609-c932-41af-88fe-f29cce9bb74c" />

<img width="1898" height="873" alt="image" src="https://github.com/user-attachments/assets/759e92df-be28-4867-81ef-9948bf641cbb" />



<!--
## 📊 Example
Imagine a VCN with two subnets:
- Public Subnet: Route table → 0.0.0.0/0 → Internet Gateway.
- Private Subnet: Route table → 0.0.0.0/0 → NAT Gateway, plus 10.10.0.0/16 → DRG for on-premises.
This setup ensures public servers are internet-facing, while private servers can reach the internet securely and connect to on-premises networks.
-->
### In short
Route tables in OCI are the backbone of network traffic control, mapping destination CIDRs to gateways or next hops. They must be carefully designed to balance connectivity and security.


