The primary mechanism for the logical separation of services and resources in Oracle Cloud Infrastructure (OCI) is compartments. 
### **Compartments:** 
These are cross-region, logical containers used to organize and isolate your OCI resources (e.g., compute instances, databases, virtual cloud networks) within your tenancy.

**Access Control:** Administrators use Oracle Identity and Access Management (IAM) policies to control who can access which resources within a specific compartment and what actions they can perform, thus enforcing segregation of duties.

**Hierarchy:** Compartments can be nested, allowing for a hierarchical organization that mirrors your organization's structure (e.g., separating resources by department, project, or environment).

**Governance:** They help in managing costs by enabling charge-back models, setting budgets, and enforcing quotas on resource consumption.

### Tenancy (Account): 
This is the root, isolated partition created for your company when you sign up for OCI. All compartments and resources ultimately reside within a single tenancy.

### Identity Domains: 
These represent a user population with associated configurations and security settings. They facilitate the management of different user types (e.g., employees vs. partners) with distinct access policies.

### Virtual Cloud Networks (VCNs): 
At the networking level, VCNs provide private, isolated network environments in the cloud. You can further segment VCNs into private and public subnets, using security lists and network security groups to control traffic flow between resources for enhanced isolation. 

## Steps to Create a Compartment in OCI
> Sign In and Navigate
* Sign in to the Oracle Cloud Console.

<img width="1918" height="975" alt="image" src="https://github.com/user-attachments/assets/82bca833-bb47-4bfc-b5c3-92e4e2aee894" />

* Open the Navigation Menu/Burger Menu.

<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/dbef6744-683f-4275-9884-437733b70540" />

* Select Identity & Security, and then under Identity, click Compartments.

<img width="1915" height="918" alt="image" src="https://github.com/user-attachments/assets/98397039-623f-4568-9b19-49e503708db3" />

> Initiate Creation
* On the Compartments page, you will see a list of existing compartments you have access to, including the default root compartment (which is named the same as your tenancy).

<img width="1916" height="965" alt="image" src="https://github.com/user-attachments/assets/284e882e-37a1-43c8-9856-41ea516a0cca" />

* Click the Create Compartment button.

<img width="1919" height="992" alt="image" src="https://github.com/user-attachments/assets/4573e91e-b993-4292-8675-176453665b91" />


> Enter Details and Finalize
* A dialog box will appear, where you must provide the following information:

* **Name:** Enter a unique name for the new compartment. This name must be unique within its parent compartment and can contain letters, numbers, periods, hyphens, and underscores.

* **Description:** Enter a friendly description for the compartment. This is mandatory and can be changed later.

* **Parent Compartment:** This is where you specify the hierarchy.

* To create a top-level compartment, select your tenancy name (the root compartment) from the list.

* To create a sub-compartment (or child compartment), select an existing, non-root compartment from the list. OCI supports hierarchies up to six levels deep.

* **Tags (Optional):** You can apply Defined Tags or Free-form Tags for organization and cost tracking.

* Click Create Compartment to finalize the creation.

The new compartment will be listed on the main Compartments page and will be available across all regions subscribed to by your tenancy.

<img width="1911" height="1013" alt="image" src="https://github.com/user-attachments/assets/a84b1705-2c26-4aa2-8ada-9f2064627705" />

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/e96c51e4-577d-4d55-a0d0-38802b15a795" />

* Click on the Compartment Name to open.

<img width="1918" height="1028" alt="image" src="https://github.com/user-attachments/assets/85bc0c83-a298-48e7-b434-092dfca8d9cc" />

* We can see the details/Information related to compartments.

<img width="1913" height="1009" alt="image" src="https://github.com/user-attachments/assets/c2a5c0a8-6989-4bfb-a95a-2915c941dbf1" />


* To create a child compartment. Click on create compartment. (By this we can create the child compartment in the current compartment.)

<img width="1915" height="1016" alt="image" src="https://github.com/user-attachments/assets/7cd377be-3b57-423d-a954-637874bc80d8" />

* Again the create compartment page will open. Provide the Name and description for the child compartment.(By default it will show current compartment as parent. we can also change this from the dropdown). Click on create compartment.

<img width="1905" height="1017" alt="image" src="https://github.com/user-attachments/assets/ee97ae61-134c-4016-b25c-b799cf03b50a" />
<img width="1898" height="972" alt="image" src="https://github.com/user-attachments/assets/0ce49cd5-9e38-4dee-b4c0-c1beb52bfeae" />

**Creation Of Users:**
The process for creating users in Oracle Cloud Infrastructure (OCI) involves working within the Identity & Access Management (IAM) service, specifically within your Identity Domain.

Here are the step-by-step instructions to create a new user account via the OCI Console:

### Navigate to the Identity Domain

* Open the Navigation Menu/ Burger Menu.

<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/dbef6744-683f-4275-9884-437733b70540" />

* Select Identity & Security.

<img width="1915" height="918" alt="image" src="https://github.com/user-attachments/assets/98397039-623f-4568-9b19-49e503708db3" />

* Under Identity, click Domains.

<img width="1904" height="964" alt="image" src="https://github.com/user-attachments/assets/6d358da5-f599-46bf-9b06-22f2bb2f9ea5" />

* Select the Default identity domain (or the specific domain you wish to manage). It shows the details.

<img width="1901" height="1015" alt="image" src="https://github.com/user-attachments/assets/cfb3ccd1-fc48-45ac-a2c1-6502f0187e6a" />

* Click on user management.

<img width="1910" height="961" alt="image" src="https://github.com/user-attachments/assets/e5351cc3-fd25-4efb-973f-f8db5d0de9f6" />

* Click on create. "Create User" page will be displayed.

<img width="1910" height="961" alt="image" src="https://github.com/user-attachments/assets/013d9b3b-90fd-495c-89db-82b9d8f0267e" />

* Enter the details and click on create user.

<img width="1916" height="1023" alt="image" src="https://github.com/user-attachments/assets/b1cfce54-9f7b-4cb8-b1e4-ee09bbdad5f1" />

* Go to users and scroll down and click on "create group" button.

<img width="1859" height="965" alt="image" src="https://github.com/user-attachments/assets/5a06f40d-293e-4560-a520-f5b6a51e58c0" />

<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/5a7989a5-fcbf-4dfe-95cb-37bfa82e9d02" />

* Enter the details. Also you can add and existing users by selecting them and click on create group.

<img width="1891" height="943" alt="image" src="https://github.com/user-attachments/assets/2f6be580-13ca-4398-8d41-9cc8e8782d58" />

* Now it displays the details of the group.

<img width="1901" height="952" alt="image" src="https://github.com/user-attachments/assets/fc987bc5-2835-488c-8c06-76c17175a39d" />

* while creating a new user we can also select pre existing groups.

<img width="1913" height="949" alt="image" src="https://github.com/user-attachments/assets/cce2c07c-8a1c-4837-90ba-5a9147eaaa8c" />

Now click on "NetworkAdmins" checkbox from list of groups shown below.

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/fa68a908-db58-43b4-acde-84fb79854a18" />

Now click on create.

<img width="1913" height="911" alt="image" src="https://github.com/user-attachments/assets/bc6449d9-fab3-4ebd-9c3d-18cdffbc150c" />



