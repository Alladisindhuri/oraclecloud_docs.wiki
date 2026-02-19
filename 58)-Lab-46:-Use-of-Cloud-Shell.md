# Cloud Shell
Cloud Shell is a browser-based command-line terminal provided by cloud platforms so you can manage cloud resources without installing tools on your local machine.

## Main Uses of Cloud Shell
1) Manage Cloud Resources

* You can create, delete, and manage resources using CLI commands:

* VMs / compute instances

* Networks & subnets

* Storage

* Databases

* Load balancers

### Example tasks:

* Start/stop servers

* List compartments/projects

* Check network configurations

2) No Local Setup Needed

You don’t need to install:

* CLI tools

* SDKs

* Authentication configs

* SSH keys locally

* Everything is ready in the browser.

3) Automation & Scripting

Cloud Shell lets you:

* Run automation scripts

* Execute deployment scripts

* Manage infrastructure using CLI or Terraform

4) Quick Server Access

You can SSH into cloud servers directly from Cloud Shell:

* ssh user@private-ip


Useful when:

* You don't want to configure local VPN or SSH tools.

5) Secure Access

Access happens within the cloud console, so:

* Credentials are preconfigured

* No need to store keys on your laptop

✅ Real-Time Example (Infra Engineer Use)

A cloud engineer may use Cloud Shell to:

* Check if a VM is running

* Troubleshoot load balancer issues

* Verify network connectivity

* Deploy new infrastructure

Eg: See the list of compartments in OCI tenenacy

1. Open Cloud shell in OCI. 

2. Click on Developer Tools. Click on cloud shell.

<img width="1916" height="955" alt="image" src="https://github.com/user-attachments/assets/e7374b61-13eb-4e1d-8524-181831609da2" />
<img width="1911" height="1025" alt="image" src="https://github.com/user-attachments/assets/740a345d-af6e-4b3b-8056-a9e04d763637" />
<img width="1915" height="852" alt="image" src="https://github.com/user-attachments/assets/7312ba3d-ca41-4d6d-a241-f5ed552ae473" />
<img width="1904" height="946" alt="image" src="https://github.com/user-attachments/assets/f3cda0db-2ddf-41cf-9084-c8fbbb11ef45" />
<img width="1908" height="837" alt="image" src="https://github.com/user-attachments/assets/3098ca68-8c73-4cb7-ab8e-8d41615cc429" />

<img width="1899" height="810" alt="image" src="https://github.com/user-attachments/assets/34005250-d6f9-49ec-8211-e1f941ad34a0" />
<img width="1914" height="784" alt="image" src="https://github.com/user-attachments/assets/1130e669-160f-4572-91c3-149e101f4546" />
<img width="1919" height="865" alt="image" src="https://github.com/user-attachments/assets/360f3055-df90-47dd-a0fe-dac5ed230231" />

To get availablity domain list from OCI Cloud shell
```
$ oci iam availability-domain list
```

<img width="1131" height="426" alt="image" src="https://github.com/user-attachments/assets/34ca9cb7-dd4e-424a-807d-d610f2c28214" />

To get the list of compartments

```
oci iam compartment list \
--compartment-id-in-subtree true \
--all \
--query "data[?\"lifecycle-state\"=='ACTIVE'].{Name:name,Status:\"lifecycle-state\",OCID:id}" \
--output table

```

<img width="1916" height="809" alt="image" src="https://github.com/user-attachments/assets/6424ad55-bcd5-4e01-8c19-38268fb14e9e" />
