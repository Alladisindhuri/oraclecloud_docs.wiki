# Three Tier Architecture

A three-tier architecture in a cloud environment is designed to provide separation of concerns, separating the user interface, the business logic, and the data management into isolated layers. This physical and logical separation is primarily achieved through networking constructs like Virtual Cloud Networks (VCNs), subnets, and security rules.

## 1. Presentation Tier (Web/Public Layer)
This is the "front door" of your application. It handles user requests and serves static content or the UI.

### Networking Components

* Public Subnet: This tier resides in a subnet with a route to an Internet Gateway.

* Load Balancer: Distributes incoming traffic across multiple web servers. It is the only component with a public IP address.

* Internet Gateway (IGW): Allows communication between the VCN and the internet.

### Infrastructure Components:

* External Load Balancer (ALB/NLB).

* Web Servers (e.g., Nginx, Apache) or Content Delivery Network (CDN) edges.

* Security: Security Lists or Network Security Groups (NSGs) allow Port 80/443 from 0.0.0.0/0.

## 2. Application Tier (Logic/Private Layer)
This layer houses the core functionality of the application. It processes data, runs business logic, and coordinates the flow of information.

### Networking Components

* Private Subnet: This tier has no direct path to the internet.

* NAT Gateway: Allows these servers to reach the internet for patches/updates without being reachable from the outside.

* Service Gateway: (Cloud specific) Allows private access to cloud services like Object Storage without using the public internet.

### Infrastructure Components

* Compute Instances (VMs), Kubernetes Pods, or Serverless Functions.

* Internal Load Balancers (to balance traffic coming from the Web Tier).

* Security: Security rules allow traffic only from the Presentation Tier's CIDR block or its Load Balancer's security group.

## 3. Data Tier (Database/Persistence Layer)
This is the innermost layer where all application data is stored and managed.

### Networking Components

* Isolated Private Subnet: Usually the most restricted network segment in the architecture.

* Database Endpoints: Private IP addresses or DNS names that are not resolvable outside the VCN.

### Infrastructure Components

* Managed Database Services (e.g., RDS, Autonomous Database) or NoSQL clusters.

* Persistent Storage volumes.

* Security: The most rigid rules. Access is allowed only from the Application Tier on the specific database port (e.g., 3306 for MySQL, 5432 for Postgres, or 1521 for Oracle).

## Requirements for Three-Tier Architecture
To implement this effectively in a cloud environment, several foundational requirements must be met:

* VCN/VPC Setup: A defined virtual network with a broad CIDR block (e.g., /16) that can be subdivided.

* Subnet Segmentation: At least one public subnet and two distinct private subnets across multiple Availability Domains (ADs) or Availability Zones (AZs) for high availability.

* State Management: The Application Tier should ideally be stateless. Session data should be stored in the Data Tier or a distributed cache so that any server can handle any request.

* Identity and Access Management (IAM): Policies that restrict which users or services can modify the infrastructure of each tier.

* Connectivity Components: Proper routing tables that direct traffic to the Internet Gateway for the public tier and the NAT Gateway for the private tiers.
