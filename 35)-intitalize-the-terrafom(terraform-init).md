# Terraform workflow
Terraform workflow is the set of steps and actions that a user follows to manage infrastructure using Terraform. The four main stages of Terraform are Write, Init, Plan, and Apply.

## Lifecycle of resource creation
The following are the general steps involved in the lifecycle of resource creation:

* Write: Author your Infrastructure as Code in a Terraform configuration file with all the required blocks.
* Init: Initialize the Terraform working directory and download any necessary plugins. This is usually done using **terraform init** command.
* Plan: Review the Terraform execution plan to see what changes will be made to the infrastructure. This is done using the **terraform plan** command. Running this command will show the actions that Terraform is going to perform when **terraform apply** command is run.
* Apply: Apply the changes to create or modify the infrastructure. Once you are comfortable with the changes shown in the output of terraform plan command, you can apply those changes using terraform apply command.

## Steps in VS Code
1. Open your terminal in VS Code (ensure you are in the same folder where your .tf files are located) and type **terraform init** 

<img width="1763" height="985" alt="image" src="https://github.com/user-attachments/assets/7bf2e5c7-7800-495d-babe-568dafe6c2e0" />

2. In your VS Code file explorer, you will now see: 

"**.terraform/**" folder: Contains the downloaded cloud drivers.

"**.terraform.lock.hcl**" : The version control file for your plugins.

<img width="1889" height="952" alt="image" src="https://github.com/user-attachments/assets/acd5ab60-7df9-4fec-95b6-821767699a78" />

3. Now create a "**.gitignore**" file and add the **.terraform/** folder. Click on New file and create **.gitignore** file. Then Commit and sync changes.

<img width="1882" height="972" alt="image" src="https://github.com/user-attachments/assets/2bfda863-cb75-4ea5-882c-b6962fe22b61" />


