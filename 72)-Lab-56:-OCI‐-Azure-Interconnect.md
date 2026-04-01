# OCI -Azure interconnect

## Fast Connect

## Express Route

Steps to configure Azure:

###  Firewall / NSG

1. Add NSG rule to allow traffic from OCI.

<img width="1908" height="872" alt="image" src="https://github.com/user-attachments/assets/c6b69208-21ee-4763-912f-4857d0ed32c4" />

2. Add a inbound rule in Azure to Allow traffic from OCI hub public subnet.

<img width="1910" height="865" alt="image" src="https://github.com/user-attachments/assets/2183fe6c-8c42-447e-908f-b77da6a8e87f" />

### Gateway(Virtual Network gateway)

1. All Services -> Networking -> Hybrid Connectivity -> Virtual Network gateway

<img width="1703" height="867" alt="image" src="https://github.com/user-attachments/assets/2c0d2d65-c96a-4705-81ba-3ea595bc276f" />
<img width="1905" height="873" alt="image" src="https://github.com/user-attachments/assets/edd1b1b8-4ebd-4433-abb9-89fd1461c3b7" />
<img width="1113" height="867" alt="image" src="https://github.com/user-attachments/assets/0c5ed862-b713-47ed-a6da-de8998d5cfbf" />
<img width="747" height="860" alt="image" src="https://github.com/user-attachments/assets/901f581d-7621-469f-9b43-c115f208f4be" />
<img width="1919" height="879" alt="image" src="https://github.com/user-attachments/assets/431e2331-ed9e-4596-84f1-3a0fb1aee8e1" />
Error came because there is not Gateway subnet in  Hub_Vnet.( We need a Dedicated Subnet to create Virtual Network Gateway)
<img width="1915" height="872" alt="image" src="https://github.com/user-attachments/assets/9cf58693-1538-44ea-be27-019e3cbd5c31" />
<img width="1910" height="864" alt="image" src="https://github.com/user-attachments/assets/4928059b-08c2-41d9-9a68-22aae82694ee" />
<img width="1911" height="868" alt="image" src="https://github.com/user-attachments/assets/f1568eab-eff6-4e2a-b922-c606b8247310" />
<img width="1665" height="874" alt="image" src="https://github.com/user-attachments/assets/6853392d-e149-402f-8405-5c173abd5678" />
<img width="978" height="873" alt="image" src="https://github.com/user-attachments/assets/f7b00afa-785d-42d8-b741-36fa7d7dd11b" />
<img width="1919" height="833" alt="image" src="https://github.com/user-attachments/assets/1f1fbc3b-7d4f-4de4-9306-5c94a7e4f881" />
<img width="1919" height="717" alt="image" src="https://github.com/user-attachments/assets/e48ace17-02ce-422e-a58e-5e352c469f50" />

### Express Route Circuits
1. Click on Express Route Circuits.

<img width="1916" height="876" alt="image" src="https://github.com/user-attachments/assets/746cf77f-88c1-4bd6-a4a1-d8c98ace540f" />
2. Select Subscription and RG(Hub_Network_RG). Select Redundancy as maximim (Since it is practice selected standard). Enter circuit name, peering location and Provider and then add tags, select Create Review and create.

<img width="1919" height="816" alt="image" src="https://github.com/user-attachments/assets/39ecf533-c804-49f0-a6d0-3dd19f1b4034" />
<img width="1518" height="865" alt="image" src="https://github.com/user-attachments/assets/c7ad1284-4c38-402e-9b3e-e119ab9bf9bb" />
<img width="1421" height="862" alt="image" src="https://github.com/user-attachments/assets/e1bf25f0-f08e-495d-ba33-b409fcbc1bf0" />
<img width="1915" height="907" alt="image" src="https://github.com/user-attachments/assets/17b737af-66da-4025-b436-a2c761d61dc0" />
<img width="1899" height="858" alt="image" src="https://github.com/user-attachments/assets/452a1135-21c7-4d1a-b8db-46abe0bef236" />

Copy the service Key from Azure OCI Circuit connect and they use it in OCI to create Fast connect.
## Steps to Configure OCI

### Security List
1. Add Security list rule to allow traffic from Azure
<img width="1898" height="846" alt="image" src="https://github.com/user-attachments/assets/596abb30-a3ff-4974-abf2-a79dcf534bb7" />
<img width="1907" height="874" alt="image" src="https://github.com/user-attachments/assets/a22a1846-e048-4ef4-82b0-eae7d3e36788" />

2. Route Rules

<img width="1511" height="750" alt="image" src="https://github.com/user-attachments/assets/46a5f0c6-5562-4395-9670-1dd96a277754" />
<img width="1918" height="726" alt="image" src="https://github.com/user-attachments/assets/cca807f5-c63c-437e-8696-7b866770f8c7" />

### Gateway(DRG attachment)
#### Fast Connect

1. Click on Networking and then select Customer Connectivity.

<img width="1916" height="917" alt="image" src="https://github.com/user-attachments/assets/848f367e-139b-4952-90f5-a7f475bf7cf8" />

2. Click on Fast Connect.

<img width="1916" height="735" alt="image" src="https://github.com/user-attachments/assets/e7523c44-149d-4c44-9ea7-9c8bbae6a11e" />

3. Click on Create Fast Connect.

<img width="1915" height="855" alt="image" src="https://github.com/user-attachments/assets/b7c7fad3-ea11-4e47-b31b-230182eea329" />

4. Select Fast Connect Partner. Select Redundant Virtual Circuit( For lab we are selecting Single Virtual Circuit).

<img width="1913" height="873" alt="image" src="https://github.com/user-attachments/assets/ea8425e0-c6fa-4ac3-8d48-03eb89a16278" />
5. Name, Partner, Enter ServiceKey
<img width="1850" height="870" alt="image" src="https://github.com/user-attachments/assets/af76d945-9ef9-4f51-8f4a-4dd76b4c499f" />

6. Enter BGP IP Addressess. (Network Team of Data center gives these IPs.
Border Gateway Protocol (BGP) is a dynamic routing protocol used to automatically share network routes between two networks.
Why BGP is used in FastConnect 💡
Automatic route exchange
Failover support (if one path fails, BGP switches)
Scalability (no manual route updates)
Multi-path routing (load sharing)

<img width="1394" height="688" alt="image" src="https://github.com/user-attachments/assets/b1ad3e7a-44fd-4a44-a3fe-60adf2577d94" />
<img width="1214" height="843" alt="image" src="https://github.com/user-attachments/assets/95b254e5-f8cb-4f64-a740-13d2a6a3e2ae" />
<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/9b1dfb4e-ee41-43eb-8e5e-d722803e59e5" />

OCI Fastconnect was created and Status is Provisioning.

<img width="1895" height="829" alt="image" src="https://github.com/user-attachments/assets/e6ea1e04-16ec-4311-b9ba-eafb1e2b140f" />
7. Click on Settings Click on Peerings. 
<img width="1495" height="863" alt="image" src="https://github.com/user-attachments/assets/e50cefff-5930-478c-a326-42ad6edfb74d" />

8. Click on View Route Table.
 
<img width="1911" height="835" alt="image" src="https://github.com/user-attachments/assets/f37cf828-b49b-48f5-a113-59fb64e1f6bb" />
<img width="1919" height="847" alt="image" src="https://github.com/user-attachments/assets/c0312ed4-60af-4d13-a879-e09b43df4c38" />

9. Check OCI Fast Connect Status changed to Provisioned.

<img width="1907" height="802" alt="image" src="https://github.com/user-attachments/assets/b209a2bd-4a70-4ece-b0b5-5630ff9f8892" />

10. Click on Created Fast Connect.

<img width="1587" height="855" alt="image" src="https://github.com/user-attachments/assets/4d2d05c6-587a-416f-ab6b-8a87572a8b69" />

11. Click on BGP Information.

<img width="1919" height="827" alt="image" src="https://github.com/user-attachments/assets/8d68dae4-02a8-4fae-b9e3-a59ac8dd933f" />

We have already created DRG attachment.

<img width="1917" height="857" alt="image" src="https://github.com/user-attachments/assets/8f5c9aab-5bf8-4dbf-a98c-c5037605599e" />
### Express Route Connection
1. Express Route Connection is still not established.
2. Go to Networking -> Virtual -> ExpressRoute Connections
3. Click on Create.
<img width="1917" height="864" alt="image" src="https://github.com/user-attachments/assets/b475243a-92c7-401f-b8ae-22e0403c0339" />
For lab we are selecting Standard, in real time select Maximum.
<img width="1649" height="871" alt="image" src="https://github.com/user-attachments/assets/7591db74-df64-41c0-8925-dd724f6611f1" />
<img width="1316" height="874" alt="image" src="https://github.com/user-attachments/assets/def23405-e278-473d-8b80-20691b445e14" />
4. Click on Netxt. Provide tags. 
<img width="1130" height="780" alt="image" src="https://github.com/user-attachments/assets/f2d41b94-12a7-466e-a630-522e07711816" />
<img width="1125" height="866" alt="image" src="https://github.com/user-attachments/assets/828d8c9d-c5b2-4ced-928d-aa961e9cb6ef" />
<img width="1866" height="833" alt="image" src="https://github.com/user-attachments/assets/e2cc8727-bae4-422c-900e-463af7080f5d" />

5. Check the Express Route Circuit.
<img width="1896" height="861" alt="image" src="https://github.com/user-attachments/assets/e44e4e3c-5b12-4e39-ac86-432e60729c7e" />
<img width="1911" height="855" alt="image" src="https://github.com/user-attachments/assets/c9194134-75fb-4537-8c3d-699cc7454824" />
6. Click on Setting -> Select Peerings -> View RouteTable
<img width="1917" height="885" alt="image" src="https://github.com/user-attachments/assets/99eaaef4-3f87-49e2-ade5-b922ecc74bef" />

7. Go to OCI -> Customer Sonnectivirt -> DRG-> Virtual Circuit attachments-> click on AutoGenerated DRG RouteTable for RPC, VC, IPSEC attachments
<img width="1912" height="831" alt="image" src="https://github.com/user-attachments/assets/339dc22e-03c7-4fd0-a63a-afcad9340451" />
We can see out going traffic from OCI
8. Click on Get all Routes

<img width="1919" height="870" alt="image" src="https://github.com/user-attachments/assets/fa77e66b-d9d3-4652-ac3c-3544376fdb18" />

9. To Check incoming traffic from Azure to OCI

Click on autogenerated Route Table for VCN attachments.Click on Get all routes
<img width="1907" height="856" alt="image" src="https://github.com/user-attachments/assets/de4c9a93-6626-4d60-ba21-91fec1f92634" />
<img width="1913" height="772" alt="image" src="https://github.com/user-attachments/assets/9d86be2c-a118-44f2-8259-884220b2b141" />
<img width="1919" height="866" alt="image" src="https://github.com/user-attachments/assets/808f61d1-85c5-4dc0-b7a0-c32f8fcb9426" />

Now check the Traffic flow from Azure server to OCI Server

<img width="1884" height="1001" alt="image" src="https://github.com/user-attachments/assets/5181eec8-cc2a-4505-8920-1140e0de1d33" />

Network Path Analysis:

<img width="1889" height="837" alt="image" src="https://github.com/user-attachments/assets/083ce984-78e8-4d2e-97c0-f4b6498c3454" />

<img width="1899" height="873" alt="image" src="https://github.com/user-attachments/assets/fa9b8db7-0667-47bf-a8f2-dcf3fa71b5aa" />

<img width="1912" height="842" alt="image" src="https://github.com/user-attachments/assets/f4fa94f8-b663-42d9-89f5-c54e32736250" />

Since Azure Ip is not there in OCI tenancy, enable onrem and run analysis.
<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/7700aa61-7023-40c9-9f5e-a9539f609297" />
<img width="1919" height="863" alt="image" src="https://github.com/user-attachments/assets/799e49a3-48dc-4c73-bf7d-6b143677ce12" />
Forward Path:
<img width="1907" height="1004" alt="image" src="https://github.com/user-attachments/assets/2611f040-f5e0-4431-9e23-e41bbf4c7198" />
<img width="1914" height="850" alt="image" src="https://github.com/user-attachments/assets/d08125e8-b09b-4019-8bf9-ab755cc54438" />
<img width="1892" height="873" alt="image" src="https://github.com/user-attachments/assets/f18fb923-2e0f-4551-8f5a-63d4af0fbcdc" />
Return Path:
<img width="1911" height="859" alt="image" src="https://github.com/user-attachments/assets/a4228364-0662-4ab5-97cd-0211d5f8544b" />

<img width="1910" height="840" alt="image" src="https://github.com/user-attachments/assets/f1ea85f6-a4ac-47d9-a491-0373c45db65b" />
<img width="1915" height="874" alt="image" src="https://github.com/user-attachments/assets/96b57b8c-b71e-4f6b-a597-7f30d1024662" />
<img width="1905" height="972" alt="image" src="https://github.com/user-attachments/assets/af3aefb1-d3cc-4023-ab92-1a06cb83f0d9" />


Network Connectivity in Azure:

<img width="1907" height="864" alt="image" src="https://github.com/user-attachments/assets/a8513684-57e4-4ca1-a6c0-64b023ec6ca4" />

<img width="1919" height="766" alt="image" src="https://github.com/user-attachments/assets/6484a844-ca1c-420e-9556-ed5420317828" />

<img width="1244" height="848" alt="image" src="https://github.com/user-attachments/assets/77bdea24-cded-4373-99a4-50dfe11b9ebf" />
