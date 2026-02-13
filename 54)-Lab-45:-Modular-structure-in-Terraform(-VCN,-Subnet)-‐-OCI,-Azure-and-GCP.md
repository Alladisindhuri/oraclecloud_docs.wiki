Modules:

1. Create a Modules folder in OCi-Terraform

<img width="401" height="546" alt="image" src="https://github.com/user-attachments/assets/10e6be6c-add8-43f1-89c8-08bb2ca2efb6" />

2. Create Vcn file and place the resource block in it.

<img width="1111" height="392" alt="image" src="https://github.com/user-attachments/assets/0224120a-007b-41b1-8172-526fdeaeecc2" />

3. Now remove the hard coding of tag by creating a local file.

<img width="1466" height="623" alt="image" src="https://github.com/user-attachments/assets/c877855e-f37e-499a-ae45-a785a0e383f9" />

4. Now in vcn for each parameter give variables and declare them in the variables file.

<img width="1521" height="739" alt="image" src="https://github.com/user-attachments/assets/40631fad-2db4-4d29-9d98-22ae555c1381" />

5. Now declre them in the Variables.tf file in modules folder.

<img width="1917" height="994" alt="image" src="https://github.com/user-attachments/assets/592f9224-0df7-44e8-b726-7999baebe314" />

6. now go to flip_app. Open vcn.tf file in flip_app folder. Now in that give modules vcn. In that we need to define thee source and give path for module

source = "./module"

<img width="1757" height="982" alt="image" src="https://github.com/user-attachments/assets/e0910712-43db-4c08-b312-eb75836749c1" />

