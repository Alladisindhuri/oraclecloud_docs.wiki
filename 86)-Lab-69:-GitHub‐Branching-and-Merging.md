# Github-Branching and Merging

GCP terraform has only one branch i.e main branch

<img width="1861" height="836" alt="image" src="https://github.com/user-attachments/assets/5c3d419b-927f-4446-a982-5bbab0af3c45" />

Pull latest code from main branch
```
git pull
```
<img width="1442" height="872" alt="image" src="https://github.com/user-attachments/assets/81e0092a-6152-4966-8033-3fe5f49a88d2" />

To create a new branch

```
git checkout -b branchname
```
<img width="1485" height="792" alt="image" src="https://github.com/user-attachments/assets/d821d985-2522-45fe-a7fe-a047702623ef" />

Now we have successfully created a branch and opened the branch.

Now any new code changes will be made in this branch. If there are any issues the main branch code is not effected. So the Main brach code will be issue/bug free code.

Update the code in the new branch(issue2)
<img width="1572" height="983" alt="image" src="https://github.com/user-attachments/assets/ad7398c7-9f0b-465a-8249-dca6dc19a78e" />

Now execute Terraform plan
<img width="1870" height="985" alt="image" src="https://github.com/user-attachments/assets/6e3afeb2-4786-4619-80cb-a53de99b303f" />

The above code changes are present in the local.

In issue2 branch i have made changes only to project file, by adding a new test project so staging only project file chnages. For now firewall file is empty.

<img width="1897" height="958" alt="image" src="https://github.com/user-attachments/assets/cd1410ca-9b8a-4aca-8f40-2604a93ba3e8" />

Add commit message and click on commit and push.

<img width="1857" height="972" alt="image" src="https://github.com/user-attachments/assets/d2db5971-9f71-436b-9bb7-589201a3afb4" />

<img width="1911" height="1017" alt="image" src="https://github.com/user-attachments/assets/116a1df3-979d-4286-a640-23697ea3994c" />

The above image says the issue2 branch is not there in remote. It is asking whether to create that branch in remote and push changes. Click on OK

<img width="1896" height="977" alt="image" src="https://github.com/user-attachments/assets/1b02ca33-8d3b-4552-9c95-a144557d7bea" />

Now the issue2 branch is created in the repo.

<img width="1865" height="935" alt="image" src="https://github.com/user-attachments/assets/9665726c-ef1b-44f9-9ea2-c70f2c45dde8" />

Now we need to create a merge request/pull request. Once the code is approved then only we need to push chanhges to the main branch.

Go to pull request and then create a pull request.

Click on pull request tab.

<img width="1862" height="868" alt="image" src="https://github.com/user-attachments/assets/0d8bf27b-00b3-45c3-9a71-0094c3542b83" />

click on compare and pull request.
<img width="1872" height="847" alt="image" src="https://github.com/user-attachments/assets/2cf3818b-2d9a-4ec2-9041-131ff2634876" />

add description and work done in that particular code.
<img width="1636" height="971" alt="image" src="https://github.com/user-attachments/assets/70305202-2df0-471b-a27e-c47e2a8e319a" />

write #2 to tag the issue in the description.
#number of the issue.

<img width="1875" height="832" alt="image" src="https://github.com/user-attachments/assets/d8c3b129-33bb-4c06-81b1-a1ed49b0cb43" />

Select the Assignee. He is the person who will deploy the code to the main once the code is reviewed and ok to merge.

<img width="1861" height="806" alt="image" src="https://github.com/user-attachments/assets/5be420c2-12ac-4c64-9fe7-0f26ce10f07f" />

Approver/reviewer is the one who will approve the code.

once the reviewer is added, the reviewer will get notification to review and approve the code.

Now click on  create pull request.
<img width="1868" height="960" alt="image" src="https://github.com/user-attachments/assets/ee2174a6-13e1-4f8a-8507-698e12b6ecd2" />
<img width="1912" height="852" alt="image" src="https://github.com/user-attachments/assets/0dda8a8a-e6be-4529-91f5-2ea741fce49b" />

Click on file changes

<img width="1882" height="826" alt="image" src="https://github.com/user-attachments/assets/ce3b22bc-16f8-4148-8859-80ffdbede09a" />
<img width="1426" height="717" alt="image" src="https://github.com/user-attachments/assets/ed96773b-2c85-4e4e-8c2a-482cc5052aa5" />

Since we linked the issue nuber in PR, he can click and see the issue and validate tehcode changes are relavant to the issue.

<img width="1802" height="858" alt="image" src="https://github.com/user-attachments/assets/d2ca3778-35f6-402a-8698-07f665c9134c" />

<img width="1655" height="863" alt="image" src="https://github.com/user-attachments/assets/09e9ccd7-c3da-4482-9ed3-71e46af65ab3" />

Reviewer will review and post comments in teh pull request.

Click on Merge pull request.
<img width="1735" height="815" alt="image" src="https://github.com/user-attachments/assets/1e5acd80-6266-4a70-9f31-b617b6c19a16" />
<img width="1642" height="885" alt="image" src="https://github.com/user-attachments/assets/eaf54892-3c8f-414d-9430-5517c919e7a2" />
<img width="1505" height="737" alt="image" src="https://github.com/user-attachments/assets/f1ca9abe-26f7-4f9a-a04d-7d8c99d97a51" />
Click on confirm Merge.
<img width="1840" height="755" alt="image" src="https://github.com/user-attachments/assets/c32c8d7e-adea-4367-a262-ce3bdef0f94c" />

Now check the code is merged to the main.
Go to code and see the changes.
<img width="1823" height="852" alt="image" src="https://github.com/user-attachments/assets/25b64748-0d85-43b7-9d83-fa4349526ab2" />

Click on commits

<img width="1898" height="850" alt="image" src="https://github.com/user-attachments/assets/b14675e6-c086-4f75-b33d-04179aca8e6d" />

Validate if the code is mergerd. Go to VS code.
Switch to main branch
```
git checkout main
```
<img width="1896" height="983" alt="image" src="https://github.com/user-attachments/assets/b17e9704-e787-44a3-8fa3-5d915cfcda33" />
Go to the project folder in the main branch.

<img width="1898" height="987" alt="image" src="https://github.com/user-attachments/assets/46eb2a20-8030-4a76-b1ba-2c259670bf7a" />

New project code is still  not reflecting since we didn't sync the changes or pull the latest code in vs code.

```
git pull
```
<img width="1872" height="976" alt="image" src="https://github.com/user-attachments/assets/7dd24ad9-07a0-49e4-b95f-cc5d2dabdf14" />

Close the issue2.

<img width="1858" height="842" alt="image" src="https://github.com/user-attachments/assets/f8dbc07c-984a-4e35-82f8-6537a11879da" />

<img width="1847" height="712" alt="image" src="https://github.com/user-attachments/assets/479e9a13-ec0e-4d75-9107-1821764e1fd8" />

we checked plan and since it is working we mergerd the code and closed the issue2.

if we get issues during terraform apply. then again create a issue3 and then work on the code and fix the issue and then repeat the whole process.



