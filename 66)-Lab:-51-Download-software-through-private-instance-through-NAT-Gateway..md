# Download software through private instance through NAT Gateway.
In the previous lab, an attempt was made to install software packages on an instance located in a private subnet. However, the installation failed because the instance did not have internet connectivity. Since instances in private subnets do not have public IP addresses, they cannot directly access external repositories or download required packages from the internet. At the same time, exposing the private instance to the internet is not recommended due to security considerations.

To address this requirement, a NAT Gateway was implemented in Oracle Cloud Infrastructure. The NAT Gateway enables instances in private subnets to initiate outbound internet connections for tasks such as downloading software packages, updates, or application dependencies, while preventing any inbound internet access to the instances. This approach maintains the security of the private subnet while allowing the necessary outbound connectivity.

## NAT Gateway
A NAT Gateway in Oracle Cloud Infrastructure is a networking service that allows instances in a private subnet to access the internet for outbound traffic, while preventing any inbound connections from the internet.

### Why do we need NAT Gateway
In Oracle Cloud Infrastructure, instances placed in a private subnet do not have public IP addresses and therefore cannot access the internet directly. A NAT Gateway is required to enable these instances to initiate outbound internet connectivity while keeping them protected from direct inbound internet traffic.

The NAT Gateway allows private instances to download software packages, perform operating system updates, retrieve application dependencies, and access external repositories or services without exposing the instance to the public internet. This approach maintains network security and isolation, as the instances remain in a private subnet and are not reachable from external networks.

Using a NAT Gateway ensures that private resources can securely communicate with external services when required, while preventing any unsolicited inbound connections from the internet. This helps organizations follow security best practices by keeping application servers private while still allowing necessary outbound connectivity.

## Step to Create Nat Gateway

1. Login OCI cloud.

2. Click on Networking. Click on Virtual cloud networks. Click on Spoke network compartment.

3. Click on vcn. Click on Gateways.

<img width="1895" height="863" alt="image" src="https://github.com/user-attachments/assets/efe6ee80-cfb9-44fa-9c1e-1cc13cf0248b" />

4. Click on Create Nat Gateway. provide name and select compartment.

<img width="1917" height="996" alt="image" src="https://github.com/user-attachments/assets/d927f9b9-951c-4cf5-9519-bfea351e493d" />

<img width="1919" height="957" alt="image" src="https://github.com/user-attachments/assets/2ce720aa-d6d2-40c9-a606-2a0a062e7a06" />

5. Now attach a route rule in the Spoke(i.e Flip_VCN) for NAT Gateway. Click on Add route rules.

<img width="1919" height="789" alt="image" src="https://github.com/user-attachments/assets/bf8643da-f0b6-4102-9c97-dfa26f96fc00" />

<img width="1918" height="944" alt="image" src="https://github.com/user-attachments/assets/58d08fdb-86e6-44bb-90e9-0b52c36ecec4" />

## Install python and Download OCI CLI package

* Install python 3 if not installed.

```
dnf install python3
```
<img width="1043" height="202" alt="image" src="https://github.com/user-attachments/assets/52c23ff8-1fe9-478a-ab99-dd9efadec0c9" />

* Switch to root and execute the command

<img width="1084" height="785" alt="image" src="https://github.com/user-attachments/assets/f110d807-d1e2-46be-8b3f-4c1a92cb8d7b" />

* Flip-Server Monitoring
<img width="1911" height="861" alt="image" src="https://github.com/user-attachments/assets/437d1adf-219b-42df-80c3-1e6273f9849c" />
<img width="1919" height="847" alt="image" src="https://github.com/user-attachments/assets/8f4b2e27-5a98-48ff-af74-0b611571db9e" />
<img width="1914" height="939" alt="image" src="https://github.com/user-attachments/assets/1ecee4d5-17a7-40c1-b704-effe4ca5314b" />
<img width="1910" height="971" alt="image" src="https://github.com/user-attachments/assets/a38cab61-282c-49d1-8ba3-c82cb0952958" />


<img width="1878" height="1050" alt="image" src="https://github.com/user-attachments/assets/4597656a-77cc-43bb-8eea-9781178c3c97" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d8c5fc50-0630-43cd-bf36-b5612f67a4d8" />

* Use the command "dnf install python3" installs the Python 3 interpreter required to run Python programs, whereas "dnf install python3-pip" installs the pip package manager used to install and manage Python-based libraries and tools such as OCI CLI.

* Command to install python 3

<img width="1041" height="771" alt="image" src="https://github.com/user-attachments/assets/38f4ad20-d4a4-4eae-a599-078f662751c4" />
* Command to install pythod 3 pip

```
dnf install python3-pip
```
<img width="1892" height="1018" alt="image" src="https://github.com/user-attachments/assets/1015f76a-b60e-45cf-a952-c8e69e8aa3b0" />

* Enter y to continue.

<img width="1071" height="782" alt="image" src="https://github.com/user-attachments/assets/28dfdee7-e0dd-4a24-acd8-c4f18445f4fe" />

* To install or upgrade oci CLI package run below command
```
python3 -m pip install oci-cli --upgrade
```

<img width="1193" height="1013" alt="image" src="https://github.com/user-attachments/assets/df4f2bcc-85cd-4d6e-81d8-cffd2115f667" />

* Verify OCI Version

```
oci --version
```
<img width="1716" height="1021" alt="image" src="https://github.com/user-attachments/assets/51faa18d-f812-46a7-8290-deffffa6373e" />

<img width="1877" height="1019" alt="image" src="https://github.com/user-attachments/assets/261eef98-dc7a-46f7-a0ba-0e1c3b6848e5" />

* Enter y

<img width="1594" height="1010" alt="image" src="https://github.com/user-attachments/assets/f90cf9f8-6133-4b2c-8980-e9b342ba0b2e" />

* Enter n, since we want top create it through server.

File location: /home/opc/.oci/config

<img width="1541" height="609" alt="image" src="https://github.com/user-attachments/assets/1c6a0182-c661-445e-b850-012b4e2da522" />

* Enter the OCID of user

* Go to console. Identity and security -> identity -> my profile -> OCID

<img width="1913" height="863" alt="image" src="https://github.com/user-attachments/assets/5484e1b4-ae80-44e7-8e2d-a3014d614f47" />

* Now copy OCID and paste in the server.

<img width="1829" height="1013" alt="image" src="https://github.com/user-attachments/assets/15d31323-5cb7-4b61-a7fd-f0198a49c36a" />

* Now copy and paste tenancy OCID
<img width="1908" height="963" alt="image" src="https://github.com/user-attachments/assets/83f1308f-03c1-4dee-a108-cf23c4308c25" />

<img width="1849" height="1021" alt="image" src="https://github.com/user-attachments/assets/8e34acfb-9865-40f2-bbbb-8fdbb7b77018" />

* Now enter the region. 
<img width="1893" height="1019" alt="image" src="https://github.com/user-attachments/assets/3d6f194f-a478-42ac-b03a-473f0db1ebbe" />

* Generate API key to login in console.

<img width="1885" height="1019" alt="image" src="https://github.com/user-attachments/assets/fa5fa88a-9d20-4cab-a914-85c07ab947ab" />

* select default: hit enter

<img width="1919" height="1015" alt="image" src="https://github.com/user-attachments/assets/2d6e0d6d-d0e4-4887-9d0d-99e8c4ce55b9" />

* Hit enter to keep default name

<img width="1904" height="1022" alt="image" src="https://github.com/user-attachments/assets/7b279310-d067-4b9c-b6e8-08a764be8224" />

* Enter a passphase: N/A for no passphase

<img width="1893" height="1009" alt="image" src="https://github.com/user-attachments/assets/dac12377-13db-4632-b238-00205a2e7c59" />

* To view config file cd filelocation

<img width="1832" height="1026" alt="image" src="https://github.com/user-attachments/assets/f2f06e5e-7e14-4969-aef3-390fddadc766" />

<img width="1895" height="1020" alt="image" src="https://github.com/user-attachments/assets/9f5c1df8-714c-4322-8f0b-79b689633cd7" />

* Run cat filename to see the contents

```
cat config
```

<img width="1910" height="1020" alt="image" src="https://github.com/user-attachments/assets/d68d5788-fad0-4853-990a-cacf0dbf1686" />


* Now we need to upload the public in console.

* Get the public key. cat filename. Copy the key.

<img width="1868" height="1017" alt="image" src="https://github.com/user-attachments/assets/dd26046a-bff7-4d0b-aec6-e62093e8c4f2" />

* Go to Console. Identidy-> domains-> users-> API key-> Add API key

<img width="1919" height="870" alt="image" src="https://github.com/user-attachments/assets/2950129f-007c-421e-8a05-e7b7ff782cc1" />

<img width="1918" height="1027" alt="image" src="https://github.com/user-attachments/assets/01cd5a2c-2da1-4e11-ab22-68446166fdd8" />

<img width="1899" height="1019" alt="image" src="https://github.com/user-attachments/assets/1bc68e41-54aa-4c09-a98e-61a36bdaf5a4" />
* Again execute the OCI CLI command to transfer the data from app server to object storage
<img width="1905" height="1021" alt="image" src="https://github.com/user-attachments/assets/f290260b-4b13-4694-9b3e-3f7bab7ea710" />


<img width="1919" height="876" alt="image" src="https://github.com/user-attachments/assets/9cc3dd38-b7ae-4ce3-bd69-57ba629f8ba2" />


Doubt:
<img width="1919" height="948" alt="image" src="https://github.com/user-attachments/assets/08c90b4d-bf95-4c7e-83f0-cf2aec21bbee" />

how is the obj storage commnad successful without creating service Gateway.


troubleshooting issue:

Without service gateway, Application files were successfully uploaded in Object storage. 

1) Issue 1: Flip VCn is public(accidently declared as public. But no Ip IP for the istance. Need to look how a private instance in a subnet(though Subnet is public) uploads successfully without Servicenow gateway

possibility: NatGateway is configured for flip vcn and custom route of flip has route rule for Nat gateway to CIDR 0.0.0.0/0

<img width="1916" height="747" alt="image" src="https://github.com/user-attachments/assets/9dab4e1c-fefe-4439-88c6-d9876b1abe70" />

Analysis:

1. Lets change the CIDR range in route rules from 0.0.0.0/0 to 172.16.0.0/29

<img width="1919" height="841" alt="image" src="https://github.com/user-attachments/assets/8a6cc78a-3b43-4f36-9cc8-80c3e0965e62" />

2. Now in flip server, lets create another dir and create test files in it. Now Zip that folder.

<img width="794" height="500" alt="image" src="https://github.com/user-attachments/assets/9741b1ad-89b4-4694-a863-89c3bc996f85" />

<img width="882" height="1017" alt="image" src="https://github.com/user-attachments/assets/f8612a89-e146-4bbb-86cf-05083f2efdad" />

<img width="1891" height="678" alt="image" src="https://github.com/user-attachments/assets/2636d1af-a468-4f7e-b758-4766a778a2b7" />

3.  From above screenshot we can understand that the instance is unable to reach the Object storage.

As we have changed the Nat Gateway CIDR range in flip server route table. So the object storage cannot reached by flip server.

<img width="1915" height="867" alt="image" src="https://github.com/user-attachments/assets/9b4045ea-6053-4bcc-a106-af1139359d74" />

4. Again Update the Route rule in Flip Server to 0.0.0.0/0. 

<img width="1916" height="960" alt="image" src="https://github.com/user-attachments/assets/6f470324-8885-4df6-83bb-5fabd2785ede" />

<img width="1907" height="1025" alt="image" src="https://github.com/user-attachments/assets/6140ecdd-1ff4-4db5-ba71-ccbebe9536c5" />

<img width="1919" height="1019" alt="image" src="https://github.com/user-attachments/assets/16f6857d-bf65-4d85-83ff-2477c01ec6fa" />

So through Nat Gateway the instance is connecting to object storage.
