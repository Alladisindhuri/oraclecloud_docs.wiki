# Creation of Security list and attaching it to subnet

## Steps to Create Security List in OCI

1. Login to OCI

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/b5ebe169-70e1-4041-aa2a-36a56c9ea215" />

2. Click on Navigation Menu/Burger Menu

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/7a758936-311f-499b-bc91-6d8e8e1e6178" />

3. Click on Networking and then Click on Virtual Cloud Networks

<img width="1907" height="837" alt="image" src="https://github.com/user-attachments/assets/500c40b4-44a0-42f3-b1da-95955ddd7d44" />


<img width="1904" height="837" alt="image" src="https://github.com/user-attachments/assets/fa5c658b-bdc6-44c2-8eb2-e96c0d4ff159" />


4.  Click on the VCN(here Hub_VCN).

<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/d908df17-e942-48ad-b558-06d3a5e3224d" />

5. Click on Security

<img width="1898" height="838" alt="image" src="https://github.com/user-attachments/assets/4bf6d3f1-2fb4-411c-9677-bd186a675e85" />

6. Click on "Create Security List".

<img width="1897" height="837" alt="image" src="https://github.com/user-attachments/assets/6d334118-a571-4bc9-9ea7-d74a0c7df835" />

7. Create Security List page will be opened.


<img width="1913" height="828" alt="image" src="https://github.com/user-attachments/assets/2da89038-6f42-46ba-80f3-b81c0bd96af9" />


8. Enter name of the Security list. You can add the Ingress and Egress rules here or you can add them later. Now click on "Create Security List".

<img width="1906" height="828" alt="image" src="https://github.com/user-attachments/assets/9aa0e2e6-f189-47af-8f23-4c7a76cc1b6a" />


<img width="1919" height="863" alt="image" src="https://github.com/user-attachments/assets/4e018187-2aac-46f1-a1d3-f09ade22b24b" />

## Steps to add the Created Security List to the Subnets

1. Login to OCI

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/b5ebe169-70e1-4041-aa2a-36a56c9ea215" />

2. Click on Navigation Menu/Burger Menu

<img width="1910" height="832" alt="image" src="https://github.com/user-attachments/assets/7a758936-311f-499b-bc91-6d8e8e1e6178" />

3. Click on Networking and then Click on Virtual Cloud Networks

<img width="1907" height="837" alt="image" src="https://github.com/user-attachments/assets/500c40b4-44a0-42f3-b1da-95955ddd7d44" />


<img width="1904" height="837" alt="image" src="https://github.com/user-attachments/assets/fa5c658b-bdc6-44c2-8eb2-e96c0d4ff159" />


4.  Click on the VCN(here Hub_VCN).

<img width="1913" height="843" alt="image" src="https://github.com/user-attachments/assets/275034fa-df9a-47ce-91a1-59439cb375f5" />

5. click on "Subnets".

<img width="1913" height="843" alt="image" src="https://github.com/user-attachments/assets/62fc6876-e15d-49b5-bd6d-4afedc6e07bf" />


<img width="1897" height="825" alt="image" src="https://github.com/user-attachments/assets/73ea2c18-617d-4aa1-a04d-9b2a462362ed" />

6. Click on a subnet to open it. Now click on Security.

<img width="1881" height="838" alt="image" src="https://github.com/user-attachments/assets/8be3292e-731f-4714-ae64-980547717df2" />


<img width="1908" height="844" alt="image" src="https://github.com/user-attachments/assets/ed419af0-5904-467f-bc5d-78538332bca7" />

7. Now remove the Default security list and add the security you have created.

<img width="1918" height="875" alt="image" src="https://github.com/user-attachments/assets/53dea1e3-c181-4ffe-a991-e350f2deb24e" />


No Remove option present in the Actions.

Note: 

* we cannot delete the default security list until we add new security list.

* So first add the security list we have created and then remove the defaulty security list.

8. Click on "Add Security List"

<img width="1915" height="820" alt="image" src="https://github.com/user-attachments/assets/ee462d10-8cf4-4461-9823-f31e478f884d" />


<img width="1914" height="864" alt="image" src="https://github.com/user-attachments/assets/1a14e1f9-e609-4717-85c3-a2f67a37e78c" />

9. Click on "Security List dropdown" and add the required Security List. Now click on "Add Security List.

<img width="1912" height="829" alt="image" src="https://github.com/user-attachments/assets/5ebe995b-72d0-42a6-8d1d-530e2597f4ae" />


<img width="1673" height="849" alt="image" src="https://github.com/user-attachments/assets/eb51aa46-0369-4e9c-aa8d-d69496116d07" />

10. Now click on Actions button against Default Security list. 

<img width="1914" height="815" alt="image" src="https://github.com/user-attachments/assets/39cbe9ba-1f46-421a-a294-7f971e50f438" />


<img width="1888" height="810" alt="image" src="https://github.com/user-attachments/assets/cc4af517-8665-4630-8e77-25fe8bba6488" />

11. Click on Remove

<img width="1918" height="811" alt="image" src="https://github.com/user-attachments/assets/0146a9f1-53b7-4cca-ad6c-787472bf1647" />

12. Repeat the same steps for other Subnets(here Private subnet)

<img width="1912" height="839" alt="image" src="https://github.com/user-attachments/assets/ff72b3c0-378c-4107-89b5-48e60a7659a7" />

Takeaway:

* We have successfully Created a Security List.
* Added them to the required Subnets.
* Removed Default Securitu List. 

