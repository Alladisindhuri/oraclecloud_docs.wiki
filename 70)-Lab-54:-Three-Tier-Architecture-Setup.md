# Three Tier Architecture Setup

1. Create three Subnets in Flip_vcn

<img width="908" height="813" alt="image" src="https://github.com/user-attachments/assets/1e231c56-c338-47fc-b7f5-d6dfb0895e33" />

Flip_Web_subnet:

<img width="1919" height="876" alt="image" src="https://github.com/user-attachments/assets/0a483df3-8feb-400b-91f2-7bffde72ce3c" />

<img width="1918" height="848" alt="image" src="https://github.com/user-attachments/assets/bd89c874-e5b2-48e1-b3c7-95dd04ac5377" />

Configure the Flip_web_subnet, Add required gateways, Route Rules, Firewall rules in Security List.

Gateway:

For Flip_VCN, we need to create Internet Gateway.

<img width="1919" height="874" alt="image" src="https://github.com/user-attachments/assets/687a2c62-088c-425a-a2eb-9bbf76fa1f57" />

<img width="1914" height="871" alt="image" src="https://github.com/user-attachments/assets/eb15ee05-8fbe-4bcd-be3c-867afda372dd" />

<img width="1918" height="872" alt="image" src="https://github.com/user-attachments/assets/d0374d27-0d70-4e2c-8789-8b04463e516d" />

Flip_Web_RT:

Click on the Web Route Table and add rules for the internet gateway.

<img width="1908" height="860" alt="image" src="https://github.com/user-attachments/assets/6cf7d2cd-59f0-4f49-8e56-f2de6b9f8a2c" />

<img width="1905" height="870" alt="image" src="https://github.com/user-attachments/assets/09584b46-bd8a-43af-b9bf-6e20949388ce" />

<img width="1914" height="865" alt="image" src="https://github.com/user-attachments/assets/6b541dbb-8a8e-44b4-b106-0d97303500fa" />

<img width="1917" height="884" alt="image" src="https://github.com/user-attachments/assets/5cc659ba-1304-4f41-aa79-e046c1fd83ca" />

Flip_Web_Subnet_Security list:

Web security list is public security list and it has Internet Gateway. So in Web_SL we allow 0.0.0.0/0 in ingress on port 80 (beacuse traffic comes from internet).

<img width="1911" height="887" alt="image" src="https://github.com/user-attachments/assets/6a610a9e-e3aa-44aa-8197-753bf838b7fe" />

<img width="1915" height="875" alt="image" src="https://github.com/user-attachments/assets/ae4b39fa-3d0a-45dc-9610-a7653de25ee8" />

<img width="1898" height="870" alt="image" src="https://github.com/user-attachments/assets/b1d2e538-3ec9-49f0-bc99-f15ad93131e3" />

Add Egress rule in Flip_Web_SL, add rule to allow traffic to reach to APP Subnet.

<img width="1919" height="870" alt="image" src="https://github.com/user-attachments/assets/19bc1294-f9bc-4110-a17e-7ee2fe688c71" />

<img width="1916" height="868" alt="image" src="https://github.com/user-attachments/assets/a6d8ffa9-f2a3-4b9c-9225-cb94acb617bb" />

Flip_APP_Subnet:

Flip_APP_Subnet_SL:

<img width="1917" height="877" alt="image" src="https://github.com/user-attachments/assets/baa74961-7e49-431d-8cb4-003f73c7d8fa" />

<img width="1915" height="864" alt="image" src="https://github.com/user-attachments/assets/6f6e70e8-35f9-4dca-96df-86bbbb8cc1a4" />

* From Flip_APP_Subnet SL egress, the traffic goes to DB. So we should make sure the traffic is allowed out the subnet. Here in APP subnet Egress we are allowing all traffic, 0.0.0.0/0.

<img width="1918" height="866" alt="image" src="https://github.com/user-attachments/assets/e5839ce8-b151-4a8d-be94-d289fecb6c3c" />

In Ingress we need to allow traffic from Web Subnet and DB Subnet. So add ingress rules.

<img width="1919" height="865" alt="image" src="https://github.com/user-attachments/assets/0edf8f21-c3b2-4514-835f-efef8c833c56" />

Flip DB Subnet:
<img width="1915" height="967" alt="image" src="https://github.com/user-attachments/assets/6a2f024b-a910-410b-a912-b2a1f9aae0b7" />

<img width="1727" height="899" alt="image" src="https://github.com/user-attachments/assets/c6073cc4-0e3e-4d45-8a0b-20bdc42e637d" />

Add ingress to allow traffic from App_Subnet and Allow all traffic to out of the db_subnet.

<img width="1916" height="870" alt="image" src="https://github.com/user-attachments/assets/5655e5b6-efe1-465b-ae58-6309cb16b449" />

<img width="1919" height="869" alt="image" src="https://github.com/user-attachments/assets/105c8491-b6ed-43da-88b8-85950f937841" />

## Load Balancer

* A load balancer distributes incoming client traffic across multiple backend servers to ensure high availability, scalability, and fault tolerance.

* In a three-tier architecture, the load balancer is placed in the web tier and receives traffic from the internet. It forwards requests to multiple web servers, which then communicate with the application tier, and finally the database tier. If any server fails, the load balancer automatically redirects traffic to healthy servers, ensuring uninterrupted service.

Why Load Balancer and Web Tier are Introduced

* In a two-tier architecture, the application servers directly communicate with the internet. To enable this communication, the application subnet must be configured as a public subnet and connected to an Internet Gateway.

* However, exposing application servers directly to the internet creates security risks, since the backend servers become publicly accessible.

* To address this problem, the architecture is extended to a three-tier model by introducing a Web Tier in front of the Application Tier.

In this design:

The Web Tier is placed in a public subnet.

* A Load Balancer is deployed in the Web Tier with a public IP address.

* The Application Tier and Database Tier remain in private subnets.

* The Load Balancer acts as the entry point for internet traffic. It receives requests from users on the internet and forwards them to the backend application servers located in the private subnet.

* This approach ensures that only the Load Balancer is exposed to the internet, while the application servers remain protected inside the private network.

Without a load balancer:

* All traffic goes to one server

* If that server fails → application becomes unavailable

* Server may become overloaded

With a load balancer:

* Traffic is distributed across multiple servers

* If one server fails → traffic goes to other healthy servers

* Application remains available and scalable



## Load Balancer Policies

### Weighted Round Robin
* Weighted Round Robin (WRR) is a load balancing algorithm used to distribute incoming requests across multiple backend servers based on assigned weights.

* Unlike the normal Round Robin method where every server receives an equal number of requests, Weighted Round Robin assigns more requests to servers with higher capacity.

#### Why Weighted Round Robin is Needed

* In real environments, backend servers may not have the same capacity. For example:

* Some servers may have more CPU and memory

* Some servers may have lower capacity

* If normal round robin is used, all servers receive equal traffic, which can overload weaker servers.

* Weighted Round Robin solves this by sending more traffic to stronger servers and less traffic to weaker servers.

### IP Hash
* IP Hash is a load balancing algorithm where the client’s IP address is used to determine which backend server will handle the request.

* The load balancer applies a hashing function on the client IP address and maps the request to a specific backend server.

* This ensures that requests from the same client IP are always directed to the same server.

#### Why IP Hash is Used

Some applications require session persistence (sticky sessions).

For example:

* User login sessions

* Shopping cart data

* Session-based applications

* If requests from the same user go to different servers, the session data may be lost unless session sharing is implemented.

* IP Hash solves this problem by consistently sending the same client to the same backend server.

#### How It Works

* The load balancer takes the client IP address.

* A hash function is applied.

* The result determines which backend server will handle the request.

Example formula (conceptually):

Server Index = Hash(Client IP) % Number of Servers

### Least Connections
* Least Connections is a load balancing algorithm that directs incoming requests to the backend server with the fewest active connections.

* Instead of distributing requests equally, the load balancer dynamically checks how many connections each server is currently handling and sends the new request to the least busy server.

#### Why Least Connections is Used

* In real-world environments, different requests may take different processing times. Some requests may finish quickly, while others may keep a connection open for longer.

* If a simple Round Robin algorithm is used, a server that is already busy might still receive more requests.

* The Least Connections algorithm prevents this by always sending traffic to the server with the lowest number of active connections.

#### How It Works

* The load balancer monitors active connections on each server.

* When a new request arrives, it checks which server has the least number of active connections.

* The request is forwarded to that server.

## Listener
A Listener is a component of a load balancer that checks for incoming client traffic on a specific protocol and port, and forwards that traffic to a backend set.

In simple terms, a listener waits for requests from clients and decides where those requests should be sent.

In Oracle Cloud Infrastructure Load Balancer, a listener connects client traffic to the appropriate backend servers through a backend set.

How a Listener Works

A client sends a request to the Load Balancer IP address.

The Listener receives the request on a specific port and protocol.

The Listener forwards the request to the configured backend set.

The backend set distributes the request to backend servers.

### Stpes to Create Load Balancer

* In Flip_Network Compartment, Click on Load balancers.

<img width="1890" height="1040" alt="image" src="https://github.com/user-attachments/assets/3033e9fe-4809-45d6-b00f-e51273d36dcc" />

* Click on Load balancer in Manage Load Balancer. 

<img width="1900" height="859" alt="image" src="https://github.com/user-attachments/assets/2692b1c8-f0a6-431c-a758-2858a6d92c8a" />

<img width="1911" height="870" alt="image" src="https://github.com/user-attachments/assets/2d1e7cc9-0784-4def-86b2-a8f92ff14b53" />

* Click on Create Load Balancer. Give Name and select the vcn and subnet.

<img width="1918" height="871" alt="image" src="https://github.com/user-attachments/assets/b02bcb63-05e5-414a-8a84-a195190911c8" />

<img width="1915" height="864" alt="image" src="https://github.com/user-attachments/assets/0db5037a-ed28-430f-9b5a-40e00cb3626f" />

* Bandwidth is the Bandwidth of internet.

<img width="1908" height="839" alt="image" src="https://github.com/user-attachments/assets/8b2e4b08-aa07-435c-b59b-646f00a81b12" />

* Select Load balancer policies, mostly select weighted round robin.

<img width="1917" height="840" alt="image" src="https://github.com/user-attachments/assets/5371ba40-fac9-4c7d-8b2c-01be6a1a62e3" />

* Select protocol and port in Health check policy.

<img width="1911" height="873" alt="image" src="https://github.com/user-attachments/assets/18cc613c-012e-4df5-8ef6-505c403642e3" />

* In Security List, always select manual.

<img width="1919" height="876" alt="image" src="https://github.com/user-attachments/assets/4ee97d69-663d-4830-b75e-6c53a76c721e" />

<img width="1911" height="856" alt="image" src="https://github.com/user-attachments/assets/0a38b2d1-a08d-4447-8841-45220e86cd04" />

* Enable logging, Select compartment, Give proper name. Select retention as three months for prod and one month for non-prod.

<img width="1916" height="865" alt="image" src="https://github.com/user-attachments/assets/31aecec6-d355-46e6-93c1-0e8601cf4090" />

* Click on Next.

<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/3d551025-4fd5-4e62-907e-3abe8285d13e" />

<img width="1919" height="864" alt="image" src="https://github.com/user-attachments/assets/21a78e44-71dc-4e05-ae78-2349ee6cd63e" />

<img width="1911" height="872" alt="image" src="https://github.com/user-attachments/assets/a83f7d0c-963c-4049-bc65-c8ef7462f7e4" />

<img width="1911" height="851" alt="image" src="https://github.com/user-attachments/assets/6ec22237-4849-4c06-89a8-e8055166af20" />

* After creating it will create and show the health of Load Balancer.

<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/498c8e29-3c40-4047-a091-a9294bb7c150" />

### Troubleshoot

Validated all the things. The load balancer is in critical because I am assuming that while creating backend sets, i have not attached any instances because there are no instances in the Flip compute and Storage. First lets create the Server and then check the health.

### Create Instance:

<img width="1246" height="773" alt="image" src="https://github.com/user-attachments/assets/f84b2725-c477-4de6-ab81-0ce0731db249" />
<img width="1912" height="876" alt="image" src="https://github.com/user-attachments/assets/af491a16-954e-4d45-a042-cfe8dcbf31ea" />
<img width="1641" height="993" alt="image" src="https://github.com/user-attachments/assets/b79bfb1a-588b-404f-b8ac-11cc23f0dd15" />

* Go to the back end set of the load balancer and add instance.

<img width="1907" height="836" alt="image" src="https://github.com/user-attachments/assets/39f1e746-d7d4-454f-a506-583fe9e23667" />
<img width="1918" height="801" alt="image" src="https://github.com/user-attachments/assets/c623c861-aaeb-451f-8dc9-e05634630502" />
<img width="1919" height="757" alt="image" src="https://github.com/user-attachments/assets/a8733749-a55b-48c9-bfc0-5f4341b24942" />

* Select the compartment and the servers. Select Manual Security list. Click on Add.

<img width="1919" height="830" alt="image" src="https://github.com/user-attachments/assets/9527d6a0-f258-4b60-a51d-34baae9cd966" />
<img width="1919" height="853" alt="image" src="https://github.com/user-attachments/assets/93ca19ef-961a-4ddf-bea7-0ce025a7009e" />
<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/7e9f8034-f294-4aae-886c-4eb2d1007587" />

* Now login to the server and install Application inside the server. Also check the OS firewall and open port 80. If the OS firewall is not open for port 80 Load balancer health will be critical.

<img width="1918" height="876" alt="image" src="https://github.com/user-attachments/assets/484fb8ff-2a42-46fa-ad0e-1913adf6afba" />

* Open the Application by hitting the public ip of loadbalancer.

<img width="1901" height="968" alt="image" src="https://github.com/user-attachments/assets/36d6c1ce-39fe-4852-a58e-ffcb4825384e" />

## High Availability Application
1. Create another instance and add it to the back end set. Install Application and open firewalls in the server to make the connection working.

<img width="1918" height="865" alt="image" src="https://github.com/user-attachments/assets/45e3bcd8-78a4-4a4f-9f99-5bc44d9340ed" />
<img width="1916" height="826" alt="image" src="https://github.com/user-attachments/assets/d0dce085-59c1-4eed-9754-37d79529d025" />
<img width="1912" height="805" alt="image" src="https://github.com/user-attachments/assets/2b08c8de-a0a2-4359-8552-0082168710b5" />

2. Install the application and open the firewalls.

Installed app in server2 and opened firewalls. the health is ok in load balancer. Flip-server is stopped, so the health is critical.

<img width="1918" height="831" alt="image" src="https://github.com/user-attachments/assets/89b515f7-e3c7-4b8d-88c5-2afc1ef90cfc" />

<img width="1919" height="532" alt="image" src="https://github.com/user-attachments/assets/8c84915d-579e-4ded-bc2f-53ac0ba3afbc" />

<img width="1917" height="963" alt="image" src="https://github.com/user-attachments/assets/fdcad50c-59ff-4560-9157-cf3d66eb87a7" />

* Start server and check load balancer health

<img width="1912" height="662" alt="image" src="https://github.com/user-attachments/assets/2cebd1b0-8b3b-4b68-b156-c0b5c4384f96" />

<img width="1916" height="813" alt="image" src="https://github.com/user-attachments/assets/b6dc6cc4-21f0-40b1-a96d-aa27d5e44db9" />

## Lets edit listner port to check the load balancer health/error.

<img width="1916" height="873" alt="image" src="https://github.com/user-attachments/assets/9cb13c6e-adc9-42b1-9e6d-434b75ba8ee4" />

<img width="1913" height="796" alt="image" src="https://github.com/user-attachments/assets/f55704ae-4d88-4a05-9a0c-a309d812baae" />

* I refreshed the load balancer health. It is showing health as ok. But when i opened the application in browser it is throwing error.

<img width="1908" height="966" alt="image" src="https://github.com/user-attachments/assets/14aa1c01-963f-43e1-8998-929a1aff1f4d" />

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/c7a95d82-9537-44fa-97ea-f250b3f0e2db" />



