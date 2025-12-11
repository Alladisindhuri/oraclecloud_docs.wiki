# Bastion Server
A Bastion server (jump host) in OCI provides secure, controlled access to private compute instances without exposing them to the public internet.
Below are the recommended steps to create a Bastion host using OCI best practices.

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

