In OCI, services like Object Storage are part of the Oracle Services Network (OSN). When a compute instance needs to access these services, it can do so either through the internet or through a private connection inside the Oracle network.

For security and architecture best practices, OCI recommends accessing Object Storage through a private connection using a Service Gateway (SGW).

## 1. Why a Private Connection is Needed for Object Storage

When a compute instance is placed in a private subnet, it does not have direct internet access. This is usually done for security reasons to protect internal workloads such as databases, application servers, and backup systems.

If the instance needs to:

* Upload backups

* Download application artifacts

* Store logs

* Retrieve configuration files

from Object Storage, it still needs a network path to reach that service.

Without a private connection, the instance would require internet access, which introduces security risks.

Using a private connection ensures:

🔹 Improved Security
Traffic never leaves Oracle’s internal network, so data is not exposed to the public internet.

🔹 No Public IP Requirement
Instances can remain in a private subnet without public IP addresses.

🔹 Compliance and Data Protection
Many organizations require that backup data and internal application artifacts stay within a private cloud network.

🔹 Reduced Attack Surface
Since the instance does not connect to the internet, it reduces risks like unauthorized access or external attacks.

## 2. What is Oracle Services Network (OSN)

The Oracle Services Network (OSN) is a private Oracle-managed network that hosts OCI services such as:

* Object Storage

* Autonomous Database

* Streaming

* Functions

* Container Registry

These services are reachable through internal Oracle infrastructure instead of the internet.

## 3. Role of Service Gateway

A Service Gateway allows resources in a VCN to privately access OCI services in the Oracle Services Network.

It acts as a secure bridge between your VCN and OCI services.

Network flow:

Compute Instance (Private Subnet) -> Service Gateway  -> Oracle Services Network (OSN)  -> Object Storage

The Service Gateway ensures that:

* Traffic remains within Oracle’s backbone network

* No public internet routing is required

* Communication with Object Storage is private and secure

4. Why Service Gateway Instead of NAT Gateway

A NAT Gateway allows private instances to access the public internet.

But for OCI services like Object Storage, using NAT means traffic flows like this:

Private Instance -> NAT Gateway -> Internet -> Object Storage

This is not ideal because:

* Traffic leaves the Oracle internal network

* It increases exposure to the internet

* It adds unnecessary routing

* With a Service Gateway, the traffic remains internal to OCI, making it faster and more secure.

5. Typical Use Case

A common scenario is application backup to Object Storage.

Example workflow:

* Application running on a compute instance generates backup files.

* The instance uploads the backup to Object Storage using OCI CLI.

* The data travels through the Service Gateway to the Oracle Services Network.

* This ensures that backup data is transferred securely without internet exposure.

## Steps to Create Service Gateway

1. Click on VCN. Click on Gateways. Click on "Create Service Gateway".

<img width="1919" height="878" alt="image" src="https://github.com/user-attachments/assets/6b45d1c1-5c7c-4f7e-a0cf-2acea7fd5f01" />

<img width="1892" height="857" alt="image" src="https://github.com/user-attachments/assets/3d47d8f2-af69-4e9d-9266-3677de389d27" />

2. Click on All IAD services in Oracle Services Network

<img width="1908" height="999" alt="image" src="https://github.com/user-attachments/assets/b2e9e22f-f2ed-439f-8250-a910e542980c" />

<img width="1912" height="880" alt="image" src="https://github.com/user-attachments/assets/a5d8b97b-d9ac-48d1-aa41-d8eaa5d244c3" />

3. Click on Routing. Select custom route table. i.e the Route attached to subnet.

<img width="1916" height="716" alt="image" src="https://github.com/user-attachments/assets/cebf8850-0642-4621-8a2f-ceda78d55967" />

<img width="1919" height="913" alt="image" src="https://github.com/user-attachments/assets/f1fd5ba3-ad8b-42e4-a008-76b04ca21ec0" />

4. Click on Add rules and create a route for ServiceGateway.

<img width="1911" height="925" alt="image" src="https://github.com/user-attachments/assets/6aaac698-92ed-41b7-aa4e-27b34c3e2915" />

<img width="1911" height="963" alt="image" src="https://github.com/user-attachments/assets/2980a190-b594-4eb4-b2ea-201250e6b5ec" />

<img width="1907" height="839" alt="image" src="https://github.com/user-attachments/assets/7f633c2d-89ff-4131-8eaf-26bf30d5873f" />

## Upload appdata files to object storage through service Gateway

1. Create some randam zip file in server.

<img width="1458" height="1027" alt="image" src="https://github.com/user-attachments/assets/14f202a8-f245-46ca-81f8-ff1b5c58daeb" />

2. Upload them in the object storage through SWG

To check if the service Gateway is routing the traffic, nit Nat Gateway. Lets us again change the CIDR for NAT gateway

<img width="1919" height="845" alt="image" src="https://github.com/user-attachments/assets/ad197c9f-7484-493e-a9dc-a218e96a2570" />

3. Now private instance nhas only one Gateway Service gateway to connect to OSN i.e object Storage.

4. Execute the OCI CLI command to uplod the files.

<img width="1913" height="1018" alt="image" src="https://github.com/user-attachments/assets/be6d4df0-ebef-4f77-af3d-b75509105d85" />

5. Files uploaded succesfully

<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/a41619b2-0278-4c1c-9b80-d517d8e21bfb" />


