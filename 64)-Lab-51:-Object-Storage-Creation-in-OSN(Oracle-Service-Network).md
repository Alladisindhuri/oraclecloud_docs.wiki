# Object Storage
Oracle Cloud Infrastructure (OCI) Object Storage is a highly scalable, durable, and cost-efficient service designed to store and manage unstructured data of virtually any type.

## Steps to Create Object Storage Through console

1. Login to OCI.
2. Click on Navigational Menu. Click on Storage. Click on Object Storage & Archive Storage.

<img width="1922" height="866" alt="image" src="https://github.com/user-attachments/assets/f5b13fb7-560b-4f9c-87f2-6633a59ad429" />

<img width="1913" height="867" alt="image" src="https://github.com/user-attachments/assets/11c4aa1e-dcf4-4a1a-8267-03e4c1d4ff40" />

3. Click on Create Bucket.

<img width="1919" height="837" alt="image" src="https://github.com/user-attachments/assets/1419ff73-97e7-452f-8277-c1860e4ab0a0" />

<img width="1912" height="837" alt="image" src="https://github.com/user-attachments/assets/69ce6371-dcf4-4d2c-914d-f48eb8c5da9b" />

4. Click on Create Bucket. Observe the visibility is Private.

<img width="1918" height="865" alt="image" src="https://github.com/user-attachments/assets/655e22d6-c84c-4138-a83a-e9cd3864c0aa" />

## Steps to upload Objects in the Buckets

1. Open the bucket where we need to upload object.

<img width="1919" height="873" alt="image" src="https://github.com/user-attachments/assets/5bd770c0-7ac3-4f70-993f-65f9c0a3e68e" />

3. Click on objects. Click on upload Objects.

<img width="1903" height="821" alt="image" src="https://github.com/user-attachments/assets/0140fe2c-f9c8-4467-bf04-b03a04f62592" />

<img width="1916" height="860" alt="image" src="https://github.com/user-attachments/assets/94ad693c-3dd5-4dfd-a6df-d0217d265e7f" />

4. Click on choose files from your computer. Click on the required file

<img width="1906" height="862" alt="image" src="https://github.com/user-attachments/assets/08506616-0dda-4de2-a28f-4f4e237cc019" />

5. Click on Next. Click on Upload objects.

<img width="1917" height="857" alt="image" src="https://github.com/user-attachments/assets/ff06aee4-00e0-40ad-af17-39961d42aae3" />

<img width="1898" height="829" alt="image" src="https://github.com/user-attachments/assets/5f792e69-fba2-4ef6-b3bd-acd858bd91af" />

6. Click on close.

<img width="1909" height="822" alt="image" src="https://github.com/user-attachments/assets/5cb71ad2-6103-4724-9549-ec0f9523f4ec" />

## Steps to create PAR(Pre authenticated Request)

1. Open the bucket where we have the object.

<img width="1919" height="867" alt="image" src="https://github.com/user-attachments/assets/0fcc6807-8f00-4d59-9acf-69ec0d47da5a" />

2. Click on Management. Click on Pre authenticated request.

<img width="1910" height="873" alt="image" src="https://github.com/user-attachments/assets/f7de692f-7eb7-4c31-81f1-44e495762565" />

<img width="1899" height="864" alt="image" src="https://github.com/user-attachments/assets/e94c5e0d-95ed-4ca9-ad8f-3c70cab677ac" />

3. Select mostly objects not buckets. if we select the buckets, all the objects in the buckets can be accessed by the user since it is pre autenticated. It is a very risky to give access to becket. Always create PAR requests for objects only.
4. Give access( permits object read etc).
5. Give expiration date.(Always select the required time donot give access to large time). click on Create preauthenticated request. 
Copy URL it will be available only one and share it with the requested user or team.
URL: https://objectstorage.us-ashburn-1.oraclecloud.com/p/mVIvCP2xLwhHxZU7UcDotpu6rkLncSRsj0YPaqPTk8P1GoDiJ6YSMXkWgA5gByo-/n/idpb2xsj9zvw/b/Flip_App_BV_Backup_Bucket/o/Cloud%20image.jpg
<img width="1912" height="879" alt="image" src="https://github.com/user-attachments/assets/69a3e246-f5e3-43ed-9c00-034474265daf" />

6. click on close. 
<img width="1891" height="775" alt="image" src="https://github.com/user-attachments/assets/2f232382-2735-4a1d-82b0-fbfd038ed6fa" />

7. Open the URL in web we can read the data.

## Life Cycle
1. Open the bucket.

<img width="1918" height="866" alt="image" src="https://github.com/user-attachments/assets/d7ba7c08-451c-4c28-8cb1-9661d5bcf8e1" />

2. If the bucket is used frequently(Do not enable auto tiering), keep buckets in standard tier. It is costly. Next we can select infrequent(cost will be less thand standard), upload is fast but download is slow. In Archeive tier download will be late. it is less costly.

3. Click on Policies.

<img width="1908" height="849" alt="image" src="https://github.com/user-attachments/assets/8c1540ad-0acf-4b0e-9647-e10da6f53a93" />

4. Click on Create policy. 

<img width="1912" height="862" alt="image" src="https://github.com/user-attachments/assets/ba3a5ee3-7dcf-45a4-b504-f8aa4cf5d5dc" />
<img width="1905" height="819" alt="image" src="https://github.com/user-attachments/assets/21fb689f-183b-4b13-aedc-bbf1364ca47a" />

5. Please add reuired IAM policies for service object storage to manage object storage for that compartment.

<img width="1910" height="851" alt="image" src="https://github.com/user-attachments/assets/1f15741e-64ab-414f-b1b2-d230ff313b47" />

6. 


 