# Oracle Kubernates Engine

Oracle Kubernetes Engine (OKE) is Oracle Cloud Infrastructure's managed Kubernetes service.

Instead of installing Kubernetes yourself on virtual machines, Oracle manages the Kubernetes control plane while the infrastructure team manages the worker nodes, networking, security, storage, and connectivity.

Why OKE:
Without OKE

You create
------------
VMs
Install Kubernetes
Install etcd
Install API Server
Install Scheduler
Install Controller Manager
Upgrade everything
Backup etcd
High Availability

Everything is your responsibility.


## With OKE

Oracle manages
---------------
API Server
Scheduler
Controller Manager
etcd
Master node HA
Patching of control plane

Infra Team manages
------------------
Worker Nodes
VCN
Subnets
Security
Load Balancers
Storage
Networking
Monitoring
Scaling

                    Users
                      |
                 OCI Load Balancer
                      |
                Kubernetes Service
                 (Managed by Oracle)
                      |
        ---------------------------------
        |            |                  |
   Worker Node1  Worker Node2     Worker Node3
      (VM)           (VM)             (VM)
        |              |                |
   Application Pods Application Pods Application Pods

                Storage
            Block Volume / FSS

## Steps to create OKE:
1. Click on navigational Menu. Click on Developer Services. In Containers & Artifacts, Click on Kubernates Clusters(OKE).

<img width="1911" height="830" alt="image" src="https://github.com/user-attachments/assets/370f213a-5c50-4657-a636-a1ac035286fc" />
<img width="1912" height="576" alt="image" src="https://github.com/user-attachments/assets/cf500357-aa2e-4c48-b87a-d558ff7f745a" />

2. Click on Create Cluster. Click on "Quick Create". Click on "Proceed".

<img width="1912" height="576" alt="image" src="https://github.com/user-attachments/assets/978add31-1d25-43af-a0f0-61ce79cbf015" />
<img width="1917" height="801" alt="image" src="https://github.com/user-attachments/assets/e568b3a5-61f8-4c27-8f58-1ede3df890af" />
<img width="1913" height="801" alt="image" src="https://github.com/user-attachments/assets/fa0dc33d-89e4-4f0d-bd39-984a14276e68" />

3. Give name, select Version, select compartment(always select compute aaaaaa7storage compartment), Always select Private End point for kubernates API enpoint( it shoudl be private: for lab we are selecting public), Node Type as Managed(if you select virtual you cannot SSH and check basic troubleshooting).
<img width="1888" height="866" alt="image" src="https://github.com/user-attachments/assets/e4ff6674-c19a-48e3-98c2-a1c90f6e7e36" />

* If we select managed we can select the shape and image, boot volume. Here we need to give SSH key pair to create the VM, using that we can SSH ionto the node and access the VM, still the kubernates cluster manages the nodes.
<img width="1279" height="989" alt="image" src="https://github.com/user-attachments/assets/997d5bfa-b076-40a6-8f60-6aa85f02bfd6" />

* if we select Virtual. We cannot select, Shape & Image, boot volume etc. Everything is managed by Oracle, we do not have any connectivity with the nodes, we cannot access the VM.
<img width="1437" height="805" alt="image" src="https://github.com/user-attachments/assets/8c949eaf-0fdf-440f-b83f-c12b36012e12" />
 
4. Select Node type as managed, Click on change Shape and select the CPUs, Memory,  Node count as 3(max real time they will select or create 6 nodes, mostly they select 3 nodes)

<img width="1919" height="857" alt="image" src="https://github.com/user-attachments/assets/4c0a7e83-0452-4ab0-b543-329bd3970ebb" />
5. Upload SSH keys.

<img width="1891" height="768" alt="image" src="https://github.com/user-attachments/assets/241cffcc-1e63-4bf9-9161-43207e0cbd96" />

6. Select Kubernates Labels. Click on Next.
<img width="1896" height="842" alt="image" src="https://github.com/user-attachments/assets/18fc0303-2c8b-4fbc-ac57-8853b09218a4" />

<img width="1906" height="845" alt="image" src="https://github.com/user-attachments/assets/5afc3831-9954-425c-a71c-8870b1afce1f" />
<img width="1886" height="868" alt="image" src="https://github.com/user-attachments/assets/9e14ba36-8853-4d36-94cf-c3ce73c1ceec" />
<img width="1894" height="859" alt="image" src="https://github.com/user-attachments/assets/eeaa97e3-57cb-44ce-8679-28667b248b9e" />
<img width="1901" height="877" alt="image" src="https://github.com/user-attachments/assets/15440564-e430-4047-ab07-3f25ef96834a" />

7. Since we are doing Quick create, the OKE is creating, VPC, Subnets, SL, Gateway, RTs.
Later we learn to create kubernates cluster creation with out Quick create, then we can select our own VPN, Subnets, configure SL, RT, Gateway.
Then we should plan the subnets in such way that, the Pod subnets is fully utilized, if there is any requirement for the new POd, we donnot have any ip in the subnet in the Pod IP subnet.

<img width="1098" height="325" alt="image" src="https://github.com/user-attachments/assets/0b79d826-1f19-43b7-9133-803b8006e87f" />

We generally select the eviction grace period as 60min.
<img width="1862" height="807" alt="image" src="https://github.com/user-attachments/assets/a0a3a494-ee4e-4a81-aa51-d5f5ca15095b" />

* Click on Create cliuster and select as Basic Cluster. Even in real time they are select Basic Cluster.
<img width="1895" height="833" alt="image" src="https://github.com/user-attachments/assets/c55422eb-40aa-4f0c-aed0-97a899fceb4e" />
<img width="1546" height="757" alt="image" src="https://github.com/user-attachments/assets/977e4440-b75d-48df-bfe2-7fe6cac563f7" />

* Click on CLose.
<img width="1872" height="840" alt="image" src="https://github.com/user-attachments/assets/70861ce0-3998-4944-8408-01f250beb1fd" />
<img width="1916" height="545" alt="image" src="https://github.com/user-attachments/assets/f33fabb8-be2b-4760-b974-b3078c3e5a61" />
<img width="1919" height="777" alt="image" src="https://github.com/user-attachments/assets/957b9162-1d52-4279-93ff-6c22b8e93f81" />
If we check the placements, it is creating a HA nodes, by creating nodes in AD1, AD2, AD3.
<img width="1865" height="833" alt="image" src="https://github.com/user-attachments/assets/3855f4b4-2323-4005-b224-2878dd07879d" />
<img width="1902" height="693" alt="image" src="https://github.com/user-attachments/assets/6f0a9d4a-ce0a-48bd-89eb-dda051b87045" />
<img width="1901" height="614" alt="image" src="https://github.com/user-attachments/assets/ea431f92-3034-495d-8bc1-87f110f84cda" />

<img width="1902" height="781" alt="image" src="https://github.com/user-attachments/assets/4852bae0-ed45-48c4-a8f2-2823b2dbed5b" />
<img width="1919" height="748" alt="image" src="https://github.com/user-attachments/assets/81803271-9c2a-46fb-a653-ed0644c906a4" />

* Click on Cluster and click on work requests.
<img width="1897" height="714" alt="image" src="https://github.com/user-attachments/assets/d3191f96-113e-471d-936e-db1c370ef473" />

* Click on Cluster create work request and check logs
<img width="1919" height="836" alt="image" src="https://github.com/user-attachments/assets/baa3ad1a-bf3c-4f88-96ff-1a0379ca4ad4" />

* In Network information, Click on VCN name, open the VCN created by kubernates.
<img width="1908" height="857" alt="image" src="https://github.com/user-attachments/assets/2e9cc164-d5c1-4e4b-9d7d-d37afb2fecbe" />

<img width="1919" height="703" alt="image" src="https://github.com/user-attachments/assets/e36501f3-fda5-4838-aeba-fa543cce43bb" />
 
Pool1 is still creating so no subnets.
<img width="1833" height="837" alt="image" src="https://github.com/user-attachments/assets/adb3092b-fd5a-45ea-8e24-80fe8e5418c9" />
<img width="1913" height="609" alt="image" src="https://github.com/user-attachments/assets/b4d2277a-3c9d-4509-8a15-e3bd4783698c" />

Node pool creation is still inProgress.

<img width="1916" height="840" alt="image" src="https://github.com/user-attachments/assets/b4db81e6-0d3b-4885-87ee-c30554b2cbca" />

<img width="1912" height="829" alt="image" src="https://github.com/user-attachments/assets/9da25730-7760-4b20-ba09-13e6ea42f0b3" />

Node Pool creation failed
<img width="1919" height="796" alt="image" src="https://github.com/user-attachments/assets/1c17ee13-a6b7-466d-b2f1-c60aafdc9c5a" />

created VCN in flip_network
<img width="1900" height="795" alt="image" src="https://github.com/user-attachments/assets/45d50537-a68d-4c95-a1aa-365f2d3731b2" />

<img width="1914" height="782" alt="image" src="https://github.com/user-attachments/assets/1ecdaf18-f5dc-4d93-be48-f9af1f1cc674" />
Node Pool created:
Go to each node anc check the monitoring
<img width="1919" height="832" alt="image" src="https://github.com/user-attachments/assets/99d1fb6c-a661-478c-89fe-3cb5bfd1448e" />
<img width="1919" height="891" alt="image" src="https://github.com/user-attachments/assets/57cfba2e-be8a-48e7-b322-bdf94f20681a" />
<img width="1919" height="727" alt="image" src="https://github.com/user-attachments/assets/7481f473-dd5b-4a1a-869b-776575118f15" />

Subnets, SL rules, RT rules:
* VCN OKE
<img width="1919" height="833" alt="image" src="https://github.com/user-attachments/assets/77ff9856-8d59-4f85-b220-9a1db60fd9f0" />

* Open node subnet. 
<img width="1917" height="780" alt="image" src="https://github.com/user-attachments/assets/4c397d75-da2d-4f93-a929-54edf67a7460" />

<img width="1897" height="843" alt="image" src="https://github.com/user-attachments/assets/88721a19-a528-4ad2-add0-b097b857cc14" />
<img width="1902" height="835" alt="image" src="https://github.com/user-attachments/assets/78aaea10-044e-47f2-b4e1-d2cb0279725f" />

* Open End[point subnet
<img width="1919" height="769" alt="image" src="https://github.com/user-attachments/assets/f7817900-4ae4-426f-9095-3d5e87964f81" />
<img width="1919" height="858" alt="image" src="https://github.com/user-attachments/assets/18e190f1-0572-444a-b846-f8a5aae8c7af" />

* Service Subnet
<img width="1852" height="743" alt="image" src="https://github.com/user-attachments/assets/0eb9796a-99b3-4c28-99a8-565335fc087f" />

<img width="1919" height="868" alt="image" src="https://github.com/user-attachments/assets/7a5f90e1-8129-4105-b1be-bb76215bf28d" />

Route Table:
<img width="1917" height="819" alt="image" src="https://github.com/user-attachments/assets/8384ff22-9260-4b53-bd83-a11d6b622317" />
Private RT ruote rules
<img width="1853" height="808" alt="image" src="https://github.com/user-attachments/assets/7ec7e859-2e0b-44eb-91cb-0ab85f846ea8" />
Public RT Route rules
<img width="1919" height="788" alt="image" src="https://github.com/user-attachments/assets/09c41b73-52d5-4b61-b61e-3ffb095170d8" />

* Node Subnet: Private Rt
<img width="1896" height="843" alt="image" src="https://github.com/user-attachments/assets/932076e2-086f-41e8-a48e-6fd6534cb984" />

* Endpoint Subnet: Public RT
<img width="1916" height="842" alt="image" src="https://github.com/user-attachments/assets/2dc20f6a-fc55-4085-b370-f3a4a83c9eb1" />

* Service Subnet: Public RT
<img width="1887" height="810" alt="image" src="https://github.com/user-attachments/assets/22ba8867-b07b-41b9-9bf5-c9d68e22b12e" />


Gateways:
<img width="1911" height="957" alt="image" src="https://github.com/user-attachments/assets/968c32b5-c8bc-43a4-ab89-3daec20e7274" />


1. The Kubernetes API Endpoint Subnet
* Name in image: oke-k8sApiEndpoint-subnet-quick-okie_cluster-59f5e507c-regional
* CIDR & Access: 10.0.0.0/28 | Private
* What it does: This houses the private endpoint for the Kubernetes API Server
* Why it's configured this way: A /28 block is small (14 usable IPs), which is perfect because only the control plane components need to live here. Because it is Private, your Kubernetes API server is completely hidden from the public internet. To run kubectl commands against this cluster, a user or CI/CD tool must be inside the VCN or connected via a VPN/Bastion session.
2. The Node Subnet
* Name in image: oke-nodesubnet-quick-okie_cluster-59f5e507c-regional
* CIDR & Access: 10.0.10.0/24 | Private
* What it does: This is where your actual worker node VMs (the instances running your application pods) are provisioned.
* Why it's configured this way: Keeping worker nodes in a Private subnet is an industry-standard security best practice. These VMs do not get public IP addresses, meaning they cannot be directly attacked from the internet. When these nodes need to download container images or updates, they securely route traffic out to the internet via an OCI NAT Gateway.
The Service Load Balancer Subnet
# * Name in image: oke-svclbsubnet-quick-okie_cluster-59f5e507c-regional
* CIDR & Access: 10.0.20.0/24 | Public
* What it does: When your application teams deploy their workloads and expose them using a Kubernetes service of type type: LoadBalancer, OCI automatically provisions a physical OCI Load Balancer inside this specific subnet.
* Why it's configured this way: It is explicitly Public because it acts as the front door for your external users. Public traffic hits the load balancers in this subnet, and the load balancers then safely route that traffic inward to the backend pods living on the private worker nodes.

## Importance of kubernates Labels:
### Scenario Without Kubernetes Labels

Imagine your cluster has three worker nodes:

* Worker-Node-01
* Worker-Node-02
* Worker-Node-03

Suppose your application must run on nodes that have:

* High CPU
* SSD storage
* Private network access

Instead of identifying these capabilities using labels, the application team hardcodes:

* nodeName: Worker-Node-02

* The application now depends on a specific server, not on the capabilities that server provides.

What Happens When the Node Fails?

Suppose:

* Worker-Node-02 crashes because of:

1) Hardware failure
2) VM failure
3) Host maintenance
4) OS corruption

In an OKE cluster, the node pool detects the unhealthy node and replaces it.

The cluster now looks like this:

* Old Cluster

Worker-Node-01
Worker-Node-02   ❌ Failed
Worker-Node-03


* New Cluster

Worker-Node-01
Worker-Node-04   ✅ New replacement
Worker-Node-03

Notice that Worker-Node-02 no longer exists.

* The Problem

The deployment still contains:

nodeName: Worker-Node-02

Kubernetes tries to place the pod on Worker-Node-02, but that node is gone.

Result:

Pod Status is Pending

* The scheduler cannot place the pod anywhere else because you've explicitly instructed it to use a node that no longer exists.

* The replacement node (Worker-Node-04) remains unused for that workload.

* This defeats Kubernetes' self-healing behavior.

How Labels Solve This

Instead of targeting a specific node:

nodeName: Worker-Node-02

the infrastructure team labels nodes based on their capabilities.

Example:

Worker-Node-01

disk=ssd
zone=primary
environment=prod


Worker-Node-02

disk=ssd
zone=primary
environment=prod


Worker-Node-03

disk=hdd
environment=dev

The application specifies:

nodeSelector:
  disk: ssd

Now the application doesn't care about the node's name.

* It only cares about the node's capabilities.

* Node Failure Again

* Worker-Node-02 fails.

OKE creates a new node:

Worker-Node-04

The infrastructure team (or node pool automation) ensures the new node has the same labels:

disk=ssd
zone=primary
environment=prod

Now Kubernetes sees:

Worker-Node-01

disk=ssd

Worker-Node-04

disk=ssd

The scheduler automatically places the pod on Worker-Node-04.

* No application changes are required.

* No redeployment is required.

* The application continues running.

Infrastructure Perspective

Labels provide abstraction.

Instead of saying:

"Run my application on Server-02."

the application says:

"Run my application on any node that has SSD storage and belongs to the production environment."

This allows the infrastructure team to:

* Replace failed nodes.
* Scale the cluster up or down.
* Perform maintenance.
* Upgrade worker nodes.
* Rotate instances.

...without requiring any changes from the application team.

Real Production Example

Imagine a production OKE cluster where all payment services require:

* SSD disks
* 16 OCPUs
* Production network
* PCI-compliant worker nodes

Instead of:

nodeName: payment-node-01

the infrastructure team labels nodes:

role=payment
disk=ssd
pci=true
environment=prod

The deployment uses:

nodeSelector:
  role: payment

If payment-node-01 is replaced by payment-node-08 during maintenance, the new node receives the same labels, and Kubernetes schedules the pods there automatically. The application team doesn't need to update their manifests. 
