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


