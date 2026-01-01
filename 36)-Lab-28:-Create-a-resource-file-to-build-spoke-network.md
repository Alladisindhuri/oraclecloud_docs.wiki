# Create a resource file to build spoke network
## Create a Compartment in OCI
### 1. Create a new file Compartment.tf in oci-terraform and add the code for creating Flip-compartment.

<img width="1908" height="828" alt="image" src="https://github.com/user-attachments/assets/88209c1c-81ac-4157-a399-483f785432e1" />

2. **Terraform Plan**:
The "**terraform plan**" command is used to create an execution plan that previews exactly what changes Terraform will make to your infrastructure, without actually applying them. This "dry run" is a critical safety mechanism in the Terraform workflow, allowing you to review and validate changes before they are implemented. 
This will create **terraform.tfstate**

3. Now execute "**terraform plan**" in git bash

<img width="1919" height="1018" alt="image" src="https://github.com/user-attachments/assets/4a75bdd3-81d3-4d54-84f0-1cd15e5e0fc1" />

4. Check the above plan in detail. It should align with what we want to achieve. If both matches then only use Terraform apply command. Otherwise look where issue present.
Here we wanted to add only one compartment, Not changing anything and also not deleting anything.

<img width="1913" height="993" alt="image" src="https://github.com/user-attachments/assets/020317cd-5485-4e69-8fb2-07fe70272911" />

5. Now execute terraform apply. 

<img width="1863" height="983" alt="image" src="https://github.com/user-attachments/assets/fb84c583-9a7b-4d28-b8ec-ce9200079722" />

6. Now validate the plan again. If it aligns with our goal then only type Yes and approve.
 
<img width="1396" height="228" alt="image" src="https://github.com/user-attachments/assets/041f0035-122f-4f0b-b8f7-b803755ec897" />
<img width="1896" height="989" alt="image" src="https://github.com/user-attachments/assets/7d0c8a22-0a50-4f9b-b06e-3a5d65002f33" />

7. Check if the Flip-compartment has created in the OCI

<img width="1896" height="858" alt="image" src="https://github.com/user-attachments/assets/f82993d9-f564-47ab-9067-4848fc9eaaa0" />

8. Now commit the changes to the Git. Add the compartment.tf file to git. Stage, Commit and ync changes.

<img width="1909" height="981" alt="image" src="https://github.com/user-attachments/assets/01d8c832-e01f-427f-912b-2d3cf74528b5" />

<img width="1844" height="951" alt="image" src="https://github.com/user-attachments/assets/2faa2b6e-3a6f-493e-9915-bd40ac9ad053" />

### terraform.tfstate file 
The terraform.tfstate file is the "Memory" or "Single Source of Truth" for your infrastructure. Think of it as a bridge that connects your code (what you want) to the actual resources in the Cloud (what exists). It acts as a private database that maps your code to real-world cloud IDs so Terraform can track, update, or delete the correct resources.

### Create Flip-network-compartment

1. Add code in compartment.tf file and then give appropriate details like name, parent, tags, description.

<img width="1454" height="713" alt="image" src="https://github.com/user-attachments/assets/3a7b419d-6c04-493e-8941-0859beb28ff6" />

<img width="1911" height="983" alt="image" src="https://github.com/user-attachments/assets/7e611ec0-8e20-4cf0-b019-2d93527cb4c2" />

2. Now commit and sync the changes to the Git hub

<img width="1905" height="990" alt="image" src="https://github.com/user-attachments/assets/496db392-55c2-4d16-baec-9b33448ab5b0" />
<img width="1914" height="927" alt="image" src="https://github.com/user-attachments/assets/16f2ff06-0db1-40e8-bf69-7bea128cdfdc" />

3. Now do terraform apply and recheck the plan. Then approve if it aligns with plan.

<img width="1215" height="707" alt="image" src="https://github.com/user-attachments/assets/4dac08fa-34b6-43a5-9aef-e19d77604a92" />

4. Flip-network-compartment is created under Flip-compartment.

<img width="1876" height="820" alt="image" src="https://github.com/user-attachments/assets/8d5c3b7b-739f-4a3f-8105-11ba8a782e6d" />

5. Add terraform.tfstate.backup and *.tfstate to .gitignore file. Stage changes, commit, sync changes.

<img width="1901" height="978" alt="image" src="https://github.com/user-attachments/assets/ff36f6ce-a9b4-4c3c-abc9-0e0ee82a2de8" />
<img width="1646" height="908" alt="image" src="https://github.com/user-attachments/assets/763cc8f1-0617-47ba-b5e3-06bc2370bc7e" />


## Create a vcn through Terraform

1. Create a new file vcn.tf in oci-terraform. 
2. Add code to create VCN.
3. Provide OCID of the compartment, Name of the vcn, cidr block and dns label.
4. Add defirned tags. Save the file.
5. Execute terraform plan. Check the plan for correctness.

<img width="1915" height="1016" alt="image" src="https://github.com/user-attachments/assets/902471b3-f756-4a26-9f57-11385a84de48" />
<img width="1382" height="942" alt="image" src="https://github.com/user-attachments/assets/2faed7a8-aa34-4b8d-841b-c0c53951005a" />

6. Stage changes, Commit and then sync.
<img width="1912" height="1023" alt="image" src="https://github.com/user-attachments/assets/ab27cfdf-2c32-4776-b6bb-993ec7e0adb8" />

7. Now execute terraform apply. again validate the plan. approve yes only if the plan is correct.
<img width="1446" height="865" alt="image" src="https://github.com/user-attachments/assets/5cb51513-8bbb-4291-86d6-a2baf3859156" />
<img width="1380" height="905" alt="image" src="https://github.com/user-attachments/assets/7760e208-ea33-4839-b048-53de4ecbbe6c" />

8. Now check OCI if the vcn is created in flip-network-compartment.
<img width="1914" height="675" alt="image" src="https://github.com/user-attachments/assets/525ae3d1-8aad-4587-8733-90c13c3c7896" />

<img width="1899" height="850" alt="image" src="https://github.com/user-attachments/assets/760da10a-647c-4c38-9fb4-f95104dac9ea" />
<img width="1912" height="729" alt="image" src="https://github.com/user-attachments/assets/bc6b8be0-bf1b-4356-bf45-89e129615572" />


##Create Internet Gateway

1. Create a file gateways.tf.
2. Add code for internet gateway.
3. Provide details like Compartment id( here flip-network-compartment), vcn id(OCID of flip-vcn), display name(internet gateway name), tags.
4. Execute terraform plan. Check for correctnetss.
5. Stage changes to the git hub. Commit and sync changes.

<img width="1915" height="987" alt="image" src="https://github.com/user-attachments/assets/ea53d787-3716-4fdd-8754-68991f0cc81f" />

6. Execute terraform apply. check for correctness then approve yes.

<img width="1470" height="927" alt="image" src="https://github.com/user-attachments/assets/bfe94e9d-64d6-4e7d-a9d4-cad55d08e661" />

<img width="1449" height="959" alt="image" src="https://github.com/user-attachments/assets/7e1d58d7-f532-45c5-973f-aeed04fefe09" />

7. Now check the OCI for internet gateway creation in flip-vcn.

<img width="1460" height="867" alt="image" src="https://github.com/user-attachments/assets/b0a414cb-3f40-44ed-9b0d-f1713eff2a02" />

## Create Route Table

1. create route_tables.tf in oci-terraform.
2. Add code for flip-vcn-public-rt.
3. Provide details like compartment id( here flip-network-compartment), vcn id(OCID of flip-vcn), display name(flip-vcn-public-rt), tags, route rules.
4. Save and execute terraform plan. Check for correctness.
5. Stage changes to the git hub. Commit and sync changes.

<img width="1887" height="994" alt="image" src="https://github.com/user-attachments/assets/3d0c6f3d-2bdb-4d58-ba71-952f213ee502" />

6. Execute terraform apply. Check for correctness. Then only approve yes.

<img width="1716" height="962" alt="image" src="https://github.com/user-attachments/assets/51ed4b98-e57e-4160-80a8-b76586363ff7" />

7. Check in OCi for route table creation.

<img width="1916" height="835" alt="image" src="https://github.com/user-attachments/assets/09706290-a372-40bf-b96b-f87c1dc98e94" />

## Create Security List

1. create security_lists.tf file in oci-terraform. 
2. Add code for Security list.
3. Provide detais like compartment_id, VCN_id, display name, ingress security rules, tags.
4. Save and execute terraform. Check for correctness.
5.Stage changes to git hub. Commit and sync changes.
6. Execute terraform apply. check for correctness. Approve yes.

<img width="1742" height="981" alt="image" src="https://github.com/user-attachments/assets/4a6529d8-482c-4c05-9d5c-d07dd1d866f2" />

7. Check if Security list is created in OCi.

<img width="1917" height="864" alt="image" src="https://github.com/user-attachments/assets/10c99601-db01-43b4-9711-d209eb640b36" />


## Subnets

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-IN style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:3.993in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:3.993in'>

<div style='direction:ltr'>


VCN | CIDR | Range start | Range end
-- | -- | -- | --
flip-vcn | 10.0.2.0/24 | 10.0.2.0 | 10.0.2.255
Public subnet | 10.0.2.0/26 | 10.0.2.0 | 10.0.2.63
Private subnet | 10.0.2.64/26 | 10.0.2.64 | 10.0.2.127
Not used | 10.0.2.128/25 | 10.0.2.128 | 10.0.2.255



</div>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>


## Create Public Subnet
1. create Subnets.tf file in oci-terraform. 
2. Add code for public subnet
3. Provide detais like compartment_id, VCN_id, display name, cidr block, dnslabel, routetable id, security list id,tags.
4. Save and execute terraform. Check for correctness.
5.Stage changes to git hub. Commit and sync changes.
6. Execute terraform apply. check for correctness. Approve yes.
<img width="1873" height="966" alt="image" src="https://github.com/user-attachments/assets/ac43e1a7-53f1-4cf8-b4ba-e8c2a2665c8b" />

7. Check OCI for Public Subnet creation.

<img width="1908" height="951" alt="image" src="https://github.com/user-attachments/assets/f07c8bfe-6492-4e47-8b48-5470ededef53" />


## Create Private subnet
1. create Subnets.tf file in oci-terraform. 
2. Add code for public subnet
3. Provide detais like compartment_id, VCN_id, display name, cidr block, dnslabel, routetable id, security list id,tags.
4. Save and execute terraform. Check for correctness.
5.Stage changes to git hub. Commit and sync changes.
6. Execute terraform apply. check for correctness. Approve yes.

<img width="1888" height="1002" alt="image" src="https://github.com/user-attachments/assets/df97a765-61e4-4d89-8e8d-0be6b3bf78cb" />

7. Check OCI for private subnet creation. I have attached public subnet route table for private subnet. Now changing it to default.

<img width="1912" height="907" alt="image" src="https://github.com/user-attachments/assets/8145bc21-b67c-4623-9567-f43cbc7a301f" />

<img width="1905" height="820" alt="image" src="https://github.com/user-attachments/assets/dd4ed743-1be0-48a5-9265-b9deb9df3e83" />

8. Changed OCID for route table in the private subnet code. applied changes.

<img width="1902" height="847" alt="image" src="https://github.com/user-attachments/assets/ae8b5ae0-d4f1-4ff8-a018-626b5492e8cf" />


