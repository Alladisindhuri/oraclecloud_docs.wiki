Prerequisites:
1. Hub VCN created 

2. Flip VCN created 

3. Subnets exist in both VCNs

4. DRG is created.

5. DRG to Hub attachment is done.

6. DRG to Spoke sttachment is done.

## Configure Route Table in Hub VCN

* Go to HUB VCN.Open Subnet(here public Subnet). Open Route table attached to it. Add route rule for flip_VCN.

<img width="1910" height="844" alt="image" src="https://github.com/user-attachments/assets/3e5161db-8ece-44f5-89b3-6e9492843aa1" />

* Click on Create Add Route Rule. Select type as Dynamic Routin Gateway, add destination CIDR Block. Select target routing gateway( Hub-to-Spoke-DRG), add description. 

<img width="1905" height="872" alt="image" src="https://github.com/user-attachments/assets/5939586c-6a01-40f0-a16c-f1e826778482" />

* Click on Add Route Rules.

<img width="1914" height="870" alt="image" src="https://github.com/user-attachments/assets/b86cb999-9d20-4a45-b781-9034c332caa8" />

## Configure Route Table in Flip_VCN(Spoke)

* Click on the Subnet(App_Subnet). Click on Route table attached through it. Add route rule for Hub. Select gateway as Dynamic Routing Gateway in type.Enter desctination CIDR, description and click on ADD.

* To create through Terraform. Open VS Code.

* Open Routetable. add route rules in the Flip_App_subnety route table.(here flip_vcn_public_rt)

<img width="1907" height="982" alt="image" src="https://github.com/user-attachments/assets/9d2ee6ba-7c00-4b8d-b71f-e3458d3903db" />

* Run Terraform plan. Validate the plan.

<img width="1910" height="1018" alt="image" src="https://github.com/user-attachments/assets/77f36854-9733-4052-9c6b-3f96febf8198" />

* Run Terraform apply.

<img width="1859" height="1004" alt="image" src="https://github.com/user-attachments/assets/bdaeb090-5104-43b2-a9d2-bec72422604e" />

* Now check if route rule is added in the flip_vcn_public_rt)

<img width="1910" height="794" alt="image" src="https://github.com/user-attachments/assets/d854b2b7-0686-492b-84a9-1582ddeb9abf" />

## Configure Security Lists

### Add Security Rules in Hub VCN SL

Go to:
Networking → Virtual Cloud Networks → Hub VCN → Security Lists

A. Ingress Rule in HUB SL (Allow traffic from Flip VCN)

<img width="1907" height="803" alt="image" src="https://github.com/user-attachments/assets/4eb6afda-6ae2-405a-bf29-79f08392f0fb" />

* Click on Add ingress rules. provide Source CIDR, destination port, description. Click on Add.

<img width="1918" height="943" alt="image" src="https://github.com/user-attachments/assets/f0d20f2b-742f-4356-8201-164036ea562b" />

<img width="1906" height="947" alt="image" src="https://github.com/user-attachments/assets/1e0683c9-7fa2-43ed-87ea-b788f0b84278" />

B. Ingress Rule in Flip_SL(Allow traffic from HUB VCN

* Click on Add ingress rules. provide Source CIDR, destination port, description. Click on Add.

* To add Ingress rules through Terraform. Open VS Code.

* Open Security Lists file. Add Ingress Rule to allow traffic from Hub_Public Subnet. Terraform Plan and Terraform Apply.

<img width="1867" height="970" alt="image" src="https://github.com/user-attachments/assets/68fb3f72-d3cf-4c1e-9139-609878b5f03b" />

<img width="1880" height="832" alt="image" src="https://github.com/user-attachments/assets/6acd045e-5e1f-45e7-a6b6-54fc272d11a3" />

Instances:

Bastion Server:

<img width="1918" height="1075" alt="image" src="https://github.com/user-attachments/assets/3fbb3337-546b-4162-9430-d4f9c6923ac3" />

<img width="1919" height="1075" alt="image" src="https://github.com/user-attachments/assets/d6d2602d-f825-4caa-94d9-379ca766499d" />

Flip App Server:

<img width="1919" height="1070" alt="image" src="https://github.com/user-attachments/assets/2018faeb-2b7b-4825-b313-4af82fae1ca7" />

<img width="1860" height="1064" alt="image" src="https://github.com/user-attachments/assets/fb38a11b-cf51-4b6c-9638-99ca6ca35811" />

Network Path Analyzer:

<img width="1912" height="868" alt="image" src="https://github.com/user-attachments/assets/02d3e222-0d60-4cf7-a0f6-6368608806e3" />

Forward path:

<img width="1917" height="1050" alt="image" src="https://github.com/user-attachments/assets/35d36f05-558a-4dda-a3cd-be16e73b4758" />

<img width="1913" height="1068" alt="image" src="https://github.com/user-attachments/assets/cf5dd310-bb13-44d1-806c-d58e6a55265f" />

Backward Path:

<img width="1904" height="841" alt="image" src="https://github.com/user-attachments/assets/7886de59-4e15-46e8-8cf7-b2e52729129a" />

<img width="1912" height="849" alt="image" src="https://github.com/user-attachments/assets/5e704837-afe2-4b9c-b80d-4d402ce3dd1f" />

<img width="1919" height="1073" alt="image" src="https://github.com/user-attachments/assets/143dc6ae-4742-40c4-9185-f86e7be65657" />

Gateways in Flip:

Flip App has two gateways.
1. Internet Gateway.
2. DRG attachment.

<img width="1915" height="881" alt="image" src="https://github.com/user-attachments/assets/fc9bfa68-c106-4fec-846b-d23ad3e10ade" />

<img width="1873" height="615" alt="image" src="https://github.com/user-attachments/assets/7d62af37-c82b-47a3-852a-1db3d6052f64" />

Network Visualizer:
Shows Flip VCN has internet Gateway.

<img width="1884" height="1045" alt="image" src="https://github.com/user-attachments/assets/b389cc63-740f-4d62-89c7-96d2db73448d" />


Since we are following Hub and Spoke model. Traffic(even internet) should come to flip through HUB.

So remove internet Gateway from Flip VCN.

<img width="1912" height="990" alt="image" src="https://github.com/user-attachments/assets/a9b2641d-2bde-42b6-850b-06d5af7ee0e1" />

<img width="1882" height="966" alt="image" src="https://github.com/user-attachments/assets/e6907266-8b7c-41af-bec1-c5d6bd12f8f3" />

<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/ce2c46d0-39fb-4c8e-b775-c0ace4a945ef" />

Network Visualizer:

<img width="1885" height="839" alt="image" src="https://github.com/user-attachments/assets/6f96a5cb-9925-4a32-836f-8fbb3b443da5" />


