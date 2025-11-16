# Policies

OCI policies are a core part of Oracle Cloud Infrastructure's Identity and Access Management (IAM) for controlling access to resources by granting permissions to users or groups.

**Structure:** A policy is a collection of one or more statements written in English. 

**Permissions:** Each statement grants permissions, specifying the subject (a group), the action (verb like manage), the resource type (e.g., instance-family), and the location (compartment or tenancy). 

**Default behavior:** Access is denied by default. Permissions must be explicitly granted with an allow statement. 

**Scope:** Policies can be attached to a tenancy (global level) or a specific compartment (local level). 

## **Levels of access:** 

Actions are defined by verbs that correspond to increasing levels of permission: 

**inspect:** List resources. 

**read:** Inspect and read data. 

**use:** Work with resources. 

**manage:** Grant all permissions. 

**Conditions:** Policies can include conditions to restrict access based on variables, such as resource tags or time of day. 

## 📝 Policy Syntax and Structure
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

## Applying policies for groups:

Default policy while creating tenancy

<img width="1917" height="643" alt="image" src="https://github.com/user-attachments/assets/d5a821c9-e970-410a-b1a9-9eac57981c3b" />

Lets see some examples to create policies for different groups based on their requirement.

### 1. Inspect: Inspect access for group name: GroupAuditors

Statement: Allow group Auditors to inspect all-resources in compartment Amazon

Steps to create policy:

Click on create policy. Give the required details and click on create.

<img width="1919" height="845" alt="image" src="https://github.com/user-attachments/assets/9a1d264e-655b-4acb-afec-dff130c4cdf9" />

<img width="1904" height="833" alt="image" src="https://github.com/user-attachments/assets/02807f50-d1fa-4498-bc63-2f0a33512ff9" />


### 2. Read: Read access for group name: TenacyViewers

Statement : Allow group TenacyViewers to read all-resources in tenancy

Steps to create policy:

Click on create policy. Give the required details and click on create.

<img width="1915" height="851" alt="image" src="https://github.com/user-attachments/assets/960f45b2-10f3-4f57-9923-7597d0d6ac34" />

<img width="1919" height="817" alt="image" src="https://github.com/user-attachments/assets/0fd4903d-754d-4c9e-bd8f-338a6d976c07" />

### 3. Use: Use access for group name: NetworkPowerUsers

Statement: Allow group NetworkPowerUsers to use virtual-network-family in tenancy


<img width="1914" height="872" alt="image" src="https://github.com/user-attachments/assets/fdce40cd-6781-4f34-9105-0c09950ff5f1" />

<img width="1915" height="823" alt="image" src="https://github.com/user-attachments/assets/20cdea3b-3ee0-46ce-a398-5991e8036e05" />

<img width="1899" height="826" alt="image" src="https://github.com/user-attachments/assets/b9c35e3e-ed05-45a2-a0d4-664fca177f21" />

### 4. Manage: manage access for group name: NetworkAdmins

Statement: Allow group NetworkAdmins to manage virtual-network-family in tenancy

<img width="1886" height="822" alt="image" src="https://github.com/user-attachments/assets/52f3457b-7076-4dbd-8441-aac5fb4eaa3c" />

<img width="1895" height="780" alt="image" src="https://github.com/user-attachments/assets/5b11cbd0-a7d1-4d3e-8a97-c494bcb8a1e1" />

<img width="1919" height="797" alt="image" src="https://github.com/user-attachments/assets/22d30500-4be5-47f0-8379-773794dcba99" />


