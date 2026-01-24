# Flip VCN to SKill VCN connectivity
## Objective 
The objective is to establish private connectivity between the Flip and Skillup spoke subnets through a centralized Hub VCN using an OCI Dynamic Routing Gateway (DRG).

This connectivity is achieved by configuring custom route rules in the Flip and Skillup application subnet route tables to forward inter-spoke traffic to the DRG via the Hub, and by defining appropriate security list rules to permit only the required traffic between the two spoke subnets.

This approach enables secure, controlled, and scalable inter-spoke communication while maintaining centralized routing and security management through the Hub.

## Configure Route table in both Spokes

### Configure Route from Skillup app to Flip App

1. Login to OCI

<img width="1791" height="836" alt="image" src="https://github.com/user-attachments/assets/8262be5a-93de-4927-8609-c8bff181e35f" />

2. Navigate to Netwroks, virtual cloud networks. Click on Skillup_network_compartment. Click on VCN.

<img width="1917" height="844" alt="image" src="https://github.com/user-attachments/assets/d0c56cd1-4d9a-412a-af4b-8656b95c331f" />

<img width="1547" height="844" alt="image" src="https://github.com/user-attachments/assets/7f14f2e7-5513-4ab6-b657-ea643ec03117" />

3. Click on Subnets. Click on Skillup_Subnet. Click on Route table(Skillup_VCN_app_rt). Click on Route Rules.

<img width="1909" height="837" alt="image" src="https://github.com/user-attachments/assets/9d482df3-e2dc-4a21-b279-be7bb9125ecc" />

4. Add route rules to allow traffic from skillup_app to Flip_app. 

<img width="1192" height="974" alt="image" src="https://github.com/user-attachments/assets/407d7012-bf28-4682-8fc4-d665bad0c521" />

<img width="1919" height="702" alt="image" src="https://github.com/user-attachments/assets/8022d7d3-0d80-46c1-80a4-92e43ef10ca9" />


###  Configure Route  to allow traffic from Flip_app to Skillup_app.

1. Click on Flip_network_compartment. Click on VCN.

<img width="1502" height="801" alt="image" src="https://github.com/user-attachments/assets/47286673-345e-4ae1-bb17-1441dc9642ad" />

2. Click on subnets. Click on Flip_subnet. Click on route table(Flip_vcn_public_rt). 

<img width="1919" height="785" alt="image" src="https://github.com/user-attachments/assets/6e358aaf-04e0-40a4-8163-5e5f69179ec0" />

<img width="1919" height="962" alt="image" src="https://github.com/user-attachments/assets/944a658b-d932-4616-919d-f6ec2eb9c5ac" />

<img width="1903" height="796" alt="image" src="https://github.com/user-attachments/assets/1050f572-d85c-47f3-aef0-021b91aea825" />


## Configure Security Lists in both spokes:

### Flip APP Security List:

1. Allows only traffic from Hub.

<img width="1908" height="853" alt="image" src="https://github.com/user-attachments/assets/c0915314-82e0-4bed-8d2f-d500059503f8" />

 2. Now we need to add rule to allow traffic from Skillup to Flip. Through terraform add SL rule in Flip SL.

<img width="1728" height="977" alt="image" src="https://github.com/user-attachments/assets/e693d8d0-e955-41dd-88a4-e8346c75795f" />

3. Flip Sl after terraform apply.

<img width="1901" height="945" alt="image" src="https://github.com/user-attachments/assets/265c9adc-42bd-47d7-872f-73d742f3f981" />


### Skillup APP Security List:

1. Allows only traffic from Hub.

<img width="1915" height="877" alt="image" src="https://github.com/user-attachments/assets/172ab555-0d6a-4b6b-a193-c26df3aa355e" />

2. Now we need to add rule to allow traffic from Flip to Skillup. Through terraform add SL in Skillup SL.

<img width="1862" height="980" alt="image" src="https://github.com/user-attachments/assets/0c7f9dd8-4c7a-410c-af00-72001e426ead" />

3. Skillup SL after terrafom apply.

<img width="1908" height="870" alt="image" src="https://github.com/user-attachments/assets/8a4c67a5-e2fe-43ae-a13e-2f5e2875532a" />

