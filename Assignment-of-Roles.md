OCI policies are a core part of Oracle Cloud Infrastructure's Identity and Access Management (IAM) for controlling access to resources by granting permissions to users or groups.

**Structure:** A policy is a collection of one or more statements written in English. 

**Permissions:** Each statement grants permissions, specifying the subject (a group), the action (verb like manage), the resource type (e.g., instance-family), and the location (compartment or tenancy). 

**Default behavior:** Access is denied by default. Permissions must be explicitly granted with an allow statement. 

**Scope:** Policies can be attached to a tenancy (global level) or a specific compartment (local level). 

**Levels of access:** 

Actions are defined by verbs that correspond to increasing levels of permission: 

**inspect:** List resources. 

**read:** Inspect and read data. 

**use:** Work with resources. 

**manage:** Grant all permissions. 

**Conditions:** Policies can include conditions to restrict access based on variables, such as resource tags or time of day. 

### 📝 Policy Syntax and Structure
Every OCI policy consists of one or more statements following a simple, clear syntax:Allow < subject > to < verb > < resource-type > in < location > [where < conditions >]

<img width="1261" height="322" alt="image" src="https://github.com/user-attachments/assets/02a3b376-0749-4772-b8ee-a1a5c2ab1a42" />

🔠 Key Policy Components

### Subject (Who): 
The entity being granted the permission:

**group <group_name>: **The most common subject; permissions apply to all users in that group.

**dynamic-group <dynamic_group_name>:** Used to grant permissions to OCI compute instances that match defined rules (known as Instance Principals).

**service <service_name>:** Grants permissions to an OCI service (e.g., service objectstorage for Object Storage).

**any-user:** Applies to all users in the tenancy.

### Verbs (What Action):
* Verbs represent a set of permissions.
* They are arranged in increasing order of privilege:

<img width="1261" height="256" alt="image" src="https://github.com/user-attachments/assets/7602bc38-918a-4576-8091-3ecf5d745819" />

### Resource-Type (Which Resource)
This specifies the resource family or type, such as:

* **all-resources:** Covers all resources in the specified location.

* **instance-family:** Covers compute instances, boot volumes, and associated resources.

* **volume-family:** Covers block volumes and backups.

* **virtual-network-family:** Covers VCNs, subnets, route tables, etc.

Applying policies for groups:

Default policy while creating tenancy

<img width="1917" height="643" alt="image" src="https://github.com/user-attachments/assets/d5a821c9-e970-410a-b1a9-9eac57981c3b" />

Lets see some examples to create policies for different groups based on their requirement.

1. Inspect: Inspect access for group name: GroupAuditors

Statement: Allow GroupAuditors to inspect all-resources in compartment Production

Steps to create policy:

Click on create policy. Give the required details and click on create.

<img width="1915" height="869" alt="image" src="https://github.com/user-attachments/assets/e298d231-ca09-4a48-a15a-b44d621ea74e" />

<img width="1903" height="846" alt="image" src="https://github.com/user-attachments/assets/ecc8720e-32ab-4176-a04d-62b24911e488" />

