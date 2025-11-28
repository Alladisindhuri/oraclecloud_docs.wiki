# Adding rules in Security List in OCI

## Security Rules
are firewall rules that control network traffic to and from virtual networks interface cards

Let's learn important aspects of security rules that needs to be understand to implement them. How to create, manage, and apply security rules varies between security lists and network security groups.

## Parts of Security Rules
* There are two types of Rules
1. Ingress : Ingress is inbound traffic to the VNIC
2. Egress : Egress is outbound traffic from the VNIC.

* **Source type and source:** For ingress rules only; the source you provide depends on the source type you choose. These source types are allowed:
Source Type :CIDR The CIDR block where the traffic originates from. Use 0.0.0.0/0 to indicate all IP addresses. The prefix is required. For example, include the /32 if specifying an individual IP address.

* **Destination type and destination:** For egress rules only; the destination you provide depends on the destination type you choose. These destination types are allowed:

* Desctination Type: CIDR The CIDR block that the traffic is destined for. Use 0.0.0.0/0 to indicate all IP addresses. The prefix is required. For example, include the /32 if specifying an individual IP address

* In OCI follows default Deny.

* OCI has confilicting rules, it will first check the less IP CIDR range and execute the rule and then checks the rule which has more IP CIDR range.

*In OCI, with the VCN subnet, if there are mutiple instances/services/resources, Security lists does noty apply. Anything is allowed.(eg: public subnet i.e 10.0.0.0/24 CIDR range i.e all the traffic in this range can communicate with each other in this range); Same for private CIDR. 

### Steps to add Ingress Rules

1. Login to OCI

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/b5ebe169-70e1-4041-aa2a-36a56c9ea215" />

2. Click on Navigation Menu/Burger Menu

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/7a758936-311f-499b-bc91-6d8e8e1e6178" />

3. Click on Networking and then Click on Virtual Cloud Networks

<img width="1907" height="837" alt="image" src="https://github.com/user-attachments/assets/500c40b4-44a0-42f3-b1da-95955ddd7d44" />


<img width="1904" height="837" alt="image" src="https://github.com/user-attachments/assets/fa5c658b-bdc6-44c2-8eb2-e96c0d4ff159" />


4.  Click on the VCN(here Hub_VCN).

<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/d908df17-e942-48ad-b558-06d3a5e3224d" />

5. Click on Security

<img width="1919" height="877" alt="image" src="https://github.com/user-attachments/assets/177ff727-9b15-4277-a0d0-b30e43d95bd9" />

6. Open the Security List(here Hub-Security-List)

<img width="1896" height="833" alt="image" src="https://github.com/user-attachments/assets/a6caf279-529e-4026-bdd6-b4e5a0d8b6dd" />

7. Click on Security rules.

<img width="1902" height="825" alt="image" src="https://github.com/user-attachments/assets/58a61b98-0c95-4fc4-ad91-0fe2eae677c2" />

8. Click on "ADD Ingress Rules. "Add Ingress Rules" page will be opened.

<img width="1916" height="837" alt="image" src="https://github.com/user-attachments/assets/da0c7d52-6736-47a4-b569-60d9486ba2e3" />

9. Select Source as CIDR, Enter Source CIDR, Destination Port Range,IP Protocol, Description( give it clear which explains the rule and easy to understand).

#### Samples of Ingress Rules:

Rule 1: Allow all Sources in port 22

* Source = CIDR
* Source CIDR = 0.0.0.0/0 [Since we need to allow all sources]
* IP Protocol = TCP
* Desctination Port Range = 22

<img width="1916" height="868" alt="image" src="https://github.com/user-attachments/assets/5d7689e8-c7c3-485a-917f-f280a1f11f2f" />

Click on Add ingress rule

<img width="1910" height="864" alt="image" src="https://github.com/user-attachments/assets/3a2523b7-41ea-4776-8130-d6b5a21b4c69" />


Rule 2: Allow 10.0.0.0/24 on port 22

* Source = CIDR
* Source CIDR = 10.0.0.0/24
* IP Protocol = TCP
* Desctination Port Range = 22

<img width="1910" height="866" alt="image" src="https://github.com/user-attachments/assets/cfdbf790-6d44-4579-b02e-4960cfaca1a7" />

Click on Add Ingress Rule

<img width="1899" height="776" alt="image" src="https://github.com/user-attachments/assets/a54857db-ce82-4876-8957-ad2e40a166db" />

Note: 
Do not create dupilicates if smaller IP subnet and a similar rule is already covered on a bigger CIDR range on also on the same destination port.
* The above two Rules, are not confiliting but rule 2 is already a part of Rule 1. 

* In Rule 1 we are allowing all the sources on destination Port 22. So allowing 10.0.0.0/24 on port 22 is already part of Rule 1.

* Remove this rule to avoid confusion.

<img width="1916" height="863" alt="image" src="https://github.com/user-attachments/assets/3a9c749f-d4d7-4e09-9550-0fef1e146777" />

<img width="1901" height="824" alt="image" src="https://github.com/user-attachments/assets/d9c6e675-6555-4a79-8c8b-ce3e021efc18" />

Rule 3: Allow all sources on Port 80 with SSH(TCP) protocol.

* Source = CIDR
* Source CIDR = 10.0.0.0/24
* IP Protocol = SSH(TCP)
* Desctination Port Range = 80

<img width="1917" height="831" alt="image" src="https://github.com/user-attachments/assets/acf9847e-ef0a-4b66-af26-ace468ee9c5c" />

Click on Add Ingress Rule

<img width="1879" height="833" alt="image" src="https://github.com/user-attachments/assets/4fa4c9d4-1183-433c-903e-2efc7f3dd4bd" />

Note: The above two rules are not conflicting and also not same rule as port numbers are different.

* Always check for the CIDR ranges(source & desctination) and also Ports(Source & Desctination)
* In the above Rule 1 and Rule 3 Though we are allowing all ranges but they are on different ports so they will be two unique rules.


### Steps to add Egress Rules

1. Login to OCI

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/b5ebe169-70e1-4041-aa2a-36a56c9ea215" />

2. Click on Navigation Menu/Burger Menu

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/7a758936-311f-499b-bc91-6d8e8e1e6178" />

3. Click on Networking and then Click on Virtual Cloud Networks

<img width="1907" height="837" alt="image" src="https://github.com/user-attachments/assets/500c40b4-44a0-42f3-b1da-95955ddd7d44" />


<img width="1904" height="837" alt="image" src="https://github.com/user-attachments/assets/fa5c658b-bdc6-44c2-8eb2-e96c0d4ff159" />


4.  Click on the VCN(here Hub_VCN).

<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/d908df17-e942-48ad-b558-06d3a5e3224d" />

5. Click on Security

<img width="1919" height="877" alt="image" src="https://github.com/user-attachments/assets/177ff727-9b15-4277-a0d0-b30e43d95bd9" />

6. Open the Security List(here Hub-Security-List)

<img width="1896" height="833" alt="image" src="https://github.com/user-attachments/assets/a6caf279-529e-4026-bdd6-b4e5a0d8b6dd" />

7. Click on Security rules.

<img width="1902" height="825" alt="image" src="https://github.com/user-attachments/assets/58a61b98-0c95-4fc4-ad91-0fe2eae677c2" />

8. Click on "ADD Egress Rules. "Add Engress Rules" page will be opened.

<img width="1914" height="833" alt="image" src="https://github.com/user-attachments/assets/b7f4b06a-6fad-4dc2-9308-3452310da71a" />

9. Select Source as CIDR, Enter Destination CIDR, Destination Port Range,IP Protocol, Description( give it clear which explains the rule and easy to understand).

#### Samples of Egress Rules:

Rule 1: Allow all sources and in protocols select All protocols

Desctination CIDR: 0.0.0.0/24
IP Protocols: All Protocols
Description: Allow all sources 

<img width="1912" height="858" alt="image" src="https://github.com/user-attachments/assets/e5e52f74-3ec1-4de7-b066-447c5067fa51" />

Click on add Egress Rules button

<img width="1910" height="852" alt="image" src="https://github.com/user-attachments/assets/c6bbbb07-0e3d-4bc5-a5f6-c16c11e20171" />
