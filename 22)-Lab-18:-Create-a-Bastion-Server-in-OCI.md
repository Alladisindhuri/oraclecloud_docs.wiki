# Bastion Server
A Bastion server (jump host) in OCI provides secure, controlled access to private compute instances without exposing them to the public internet.
Below are the recommended steps to create a Bastion host using OCI best practices.

Instance Shape:
Shape is combination of Memory, CPU, Processor.

Instance Image:
image contains:

* Operating System (Linux / Windows)

* Pre-installed packages

* Configuration settings

* Boot volume template

Think of it like a blueprint for your server.

##Steps to Create a Bastion Server in OCI

1. Login to OCI. Click on Identity and Security. Click on Compartments. (perform Step 1 & 2 only if you don't have a serperate compartment for bastion server.)

<img width="1919" height="660" alt="image" src="https://github.com/user-attachments/assets/65911abe-05ce-4702-aee7-cc08d7df10ce" />

2. Click on Hub-Compartment. Now click on **"Create compartment"** in **"Child Compartment"** Section. Enter the Details and Click on **"Create Compartment"**

<img width="1913" height="859" alt="image" src="https://github.com/user-attachments/assets/4d6a1f09-4024-4a08-a747-5aa084ece47c" />
<img width="1879" height="836" alt="image" src="https://github.com/user-attachments/assets/c1c8151a-bd95-4bc0-be5e-80976f92a8c0" />

3. Now Click on Navigational Menu/Burger Menu. Click on **"Compute"**, Click on **"Instances"**. Click on **"Create Instance"**.

<img width="1915" height="850" alt="image" src="https://github.com/user-attachments/assets/0ef2523d-56ea-4f47-ad21-e2596d71a4aa" />
<img width="1915" height="533" alt="image" src="https://github.com/user-attachments/assets/ddeb7223-caa6-4cee-b266-a0fa0d614492" />

4. Give the Name as "Bastion-Server", Select Compartment which we have created above(i.e Hub-Compute-And-Storage-Compartment), Select reuired AD( Here select AD1)

<img width="1915" height="867" alt="image" src="https://github.com/user-attachments/assets/ea51a2c6-450e-456a-b9fa-e25da9b7d37f" />


4. In "Image and Shape" section. click on " Change image". Select image as Oracle(It is free in OCI/ if there is any specific requirement for OS please select the desired from the List.) Select "Hub-Compute-And-Storage-Compartment. Select desired Image name from list. Then click on "Select Image".

<img width="1916" height="880" alt="image" src="https://github.com/user-attachments/assets/370b8b8f-91b9-4288-ac44-a927182b9b28" />

5. click on "Change Shape".Select virtual machine. Select desired "Shape Series". If you click on the shape name and you can select no.of OCPUs and memory based on requirement.  Then click on "Select Shape".

<img width="1907" height="861" alt="image" src="https://github.com/user-attachments/assets/15e53e21-05bd-41ba-85dc-58c39ed39587" />

<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/38245eb4-ca93-44f3-a02b-8696e1769464" />

6. Select Tags.

<img width="1893" height="826" alt="image" src="https://github.com/user-attachments/assets/28fe5fda-343e-4bd6-8b24-f4ad246e05aa" />

7. Click on Next. Now page moves to Security. We are not doing any changes in Security as of now.

8. Click on Next. Now page moves to Networking.  In Primary Network, Select "select existing virtual cloud network". (Always select public subnet in the VCN).

<img width="1892" height="853" alt="image" src="https://github.com/user-attachments/assets/ac5ac467-085e-493e-9d97-13455bcd8b94" />

9. In "Private IPv4 assignments, select automatically assign private IPv4 address. In Public IPv4 address assignments, enable "Automatically assign public IPv4 address" 

<img width="1910" height="958" alt="image" src="https://github.com/user-attachments/assets/a62ec3e0-6b15-48d7-9d7c-bb1059cd6499" />

10. In Add SSH key sections. Select "Generate a key pair for me" option. Download the Private key(very important. Save/Document this carefully. If lost cannot be found again). Download Public Key.

<img width="1885" height="844" alt="image" src="https://github.com/user-attachments/assets/e6237a81-3457-4e7d-8038-217823496a57" />

11. Click on Next. We can select custom Boot volume(In real time, select custom Boot and select 100 GB minimum to upgrades. Click on Next.

<img width="1910" height="846" alt="image" src="https://github.com/user-attachments/assets/76bc45da-f22d-472f-a52f-33594e4458b3" />

12. Review all the details. View estimated Cost.

<img width="1885" height="780" alt="image" src="https://github.com/user-attachments/assets/4c9f7c8e-0194-47fe-9a09-61d3e13f52f2" />

<img width="1594" height="821" alt="image" src="https://github.com/user-attachments/assets/361f98bd-0935-499c-a350-0cfb0112e1a5" />

<img width="1861" height="843" alt="image" src="https://github.com/user-attachments/assets/c49a8525-6db6-48b7-90a4-40aa2e01ee30" />

<img width="1871" height="834" alt="image" src="https://github.com/user-attachments/assets/e534781f-fe60-47a1-a846-606dae907c1d" />

<img width="1887" height="828" alt="image" src="https://github.com/user-attachments/assets/4ebee4bb-cbb4-4be0-86f9-ceeec3a37175" />

<img width="1916" height="860" alt="image" src="https://github.com/user-attachments/assets/b685861b-3580-4046-b326-45401e501ede" />

13. Click on Create. Click on Details and Tags.

<img width="1906" height="859" alt="image" src="https://github.com/user-attachments/assets/4aa18cdc-1160-41ec-b650-fa3655aa746b" />

<img width="1903" height="867" alt="image" src="https://github.com/user-attachments/assets/9b20bbee-ffde-415a-833d-18728e6673d9" />

<img width="1904" height="862" alt="image" src="https://github.com/user-attachments/assets/6397f985-d6e4-43fd-99db-6b7a1fb90fe3" />

<img width="1911" height="725" alt="image" src="https://github.com/user-attachments/assets/87f10860-b79c-44c7-8def-de3d38641366" />

14. Click on Networking.

<img width="1915" height="818" alt="image" src="https://github.com/user-attachments/assets/90416282-6be4-4f50-bc49-202c84907058" />

<img width="1901" height="847" alt="image" src="https://github.com/user-attachments/assets/a1e1a189-27bf-49e6-8a11-06063beef363" />

15. click on Storage.

<img width="1896" height="839" alt="image" src="https://github.com/user-attachments/assets/c382fd7e-ebdd-4c00-a8c2-89a061940d90" />

## Convert Private Key format to ppk format in PuttyGen:

1. Open PuttyGen. click on Load. Select Private Key. click on Open.

<img width="912" height="582" alt="image" src="https://github.com/user-attachments/assets/5985ec6e-6047-4a76-bf9a-678b6de64a36" />

<img width="784" height="567" alt="image" src="https://github.com/user-attachments/assets/81c4745e-2d54-4eb4-ae53-d5b557707cd4" />

2. click on Save Private key. Give name.Save in your computer.

<img width="1872" height="847" alt="image" src="https://github.com/user-attachments/assets/592f0e3f-894c-486f-832a-84413e39eb00" />

## Login to the Bastion server in putty
 
1. Open Putty

2. Copy public ip from the instance(bastion server). Now paste this in the Host name in putty.

<img width="587" height="531" alt="image" src="https://github.com/user-attachments/assets/41bc34ea-dd3d-439a-b767-7ab6a2aa5538" />

3. Now select the "SSH" in the connections.

<img width="591" height="534" alt="image" src="https://github.com/user-attachments/assets/99814618-2e97-40d4-90d2-8a5eda74bde8" />

4.  Click on Auth( No option to browse ppk file). Click on credentials.

<img width="583" height="546" alt="image" src="https://github.com/user-attachments/assets/98486ae7-a27c-411c-9572-e5c3a2a18679" />

<img width="921" height="602" alt="image" src="https://github.com/user-attachments/assets/195d769f-60e9-4110-93e7-a4da430bf617" />

<img width="592" height="545" alt="image" src="https://github.com/user-attachments/assets/7b9b0806-f1b9-4548-b42b-c364cf031154" />

5. Click on open. enter username as "opc". Hit enter.

<img width="802" height="516" alt="image" src="https://github.com/user-attachments/assets/a933b969-8735-436c-8b06-922d7c6e334e" />


## To terminate the Instance

1. Click on the Actions button on the instance. Click on Terminate.

<img width="1908" height="856" alt="image" src="https://github.com/user-attachments/assets/6b23424d-1efc-472a-9b4a-f4ddebf4aafd" />

2. Pop-up appears as below. Make sure to select the permenately delete the attached Boot volume option. Then click on "Termiante instance"

<img width="1909" height="836" alt="image" src="https://github.com/user-attachments/assets/0a060d44-4f8b-4400-aac7-a16bdde352a9" />


