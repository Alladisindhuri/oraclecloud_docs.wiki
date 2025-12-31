# Create a resource file to build spoke network
## Create a Compartment in OCI
### 1. Create a new file Compartment.tf and add the code for creating Flip-compartment.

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

