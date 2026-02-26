# Jump Server

A Jump Server (also called a Bastion Host) is a secure server used as an entry point to access private resources inside a network.

Instead of allowing direct access to internal servers, users first connect to the jump server and then access internal systems from there.

## Why a Jump Server Is Needed

In cloud environments, internal servers are usually placed in private subnets with no public internet access.

### A jump server provides

* Controlled access to private servers

* Reduced security exposure

* Centralized access monitoring

* Secure administration path

Typically:

* Jump server is placed in a public subnet.

* Application and database servers are in private subnets.

## Security Best Practices

* A jump server should:

* Allow access only from corporate IPs or VPN.

* Use multi-factor authentication.

* Log all login activity.

* Restrict user permissions.

* Use key-based authentication instead of passwords.

* Be regularly patched and monitored.

Create Bastion Server:
<img width="1655" height="1012" alt="image" src="https://github.com/user-attachments/assets/cd6b8bc0-0084-4747-8424-96e055ca27ed" />
<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/b790b6a6-a754-4a40-9955-d1bb1870160d" />
<img width="1909" height="928" alt="image" src="https://github.com/user-attachments/assets/d9fe2bf4-ddef-4e0c-9b48-87852e13591e" />

Create Flip Server:


login to the Bastion Server:

1. Open Putty. Login to the bastion server using public Ip.

<img width="1862" height="981" alt="image" src="https://github.com/user-attachments/assets/24d146e5-9d5a-4bac-9a0e-c218391f25ac" />

2. Switch to the root by using command

```
sudo su - root

```
<img width="1613" height="660" alt="image" src="https://github.com/user-attachments/assets/e5326164-e01f-422a-9e5a-e4c87975d067" />

3. Create a folder/directory keys and store private key in pem format.

command mkdir drectory name

```
mkdir keys
```

4. Execute ls -lrth to see the list of files in the long list(l) reverse order(r) latest modified(t) in human readable time format(h) {-lrth}

```
ls -lrth
```

<img width="1847" height="1004" alt="image" src="https://github.com/user-attachments/assets/0d554206-53fe-4f87-8f97-5d086afad598" />

So by above there are zero files in keys directory.

5. Open Keys directory. Create a file key and edit it. in the file add the private key in pem format.

<img width="1537" height="804" alt="image" src="https://github.com/user-attachments/assets/31a95142-da3e-415c-be21-295df7d71404" />

```
vi filename.pem
```

```
vi privateKey.pem
```

<img width="1868" height="1013" alt="image" src="https://github.com/user-attachments/assets/7e6033cb-c1be-4e3a-b27b-fe280babba52" />

Now the file opens in vi editor. type i for insert mode i.e to edit text.

<img width="1487" height="1011" alt="image" src="https://github.com/user-attachments/assets/9abfa1ed-6b82-431b-be4e-20d2000a57a5" />

To paste right click. Now to escape from edit mode. Hit esc button. (make sure no spaces or extra characters are there in the file.

* Now enter :wq to save and exit the file. Hit enter.

<img width="1697" height="1011" alt="image" src="https://github.com/user-attachments/assets/7448c03f-8ad9-4b4c-a418-f8cccdfb0448" />

* Execute the below command to see list of files in keys dir.

```
ls -lrth
```
<img width="1905" height="1016" alt="image" src="https://github.com/user-attachments/assets/761c6a82-be05-415a-972c-ebf5c77f8573" />

Remove the read access to groups and users for the privateKey file

```
chmod 600 filename.extension
```

```
chmod 600 privateKey.pem
```

<img width="1341" height="740" alt="image" src="https://github.com/user-attachments/assets/7524e6ab-694a-463e-9dc3-b1151c886133" />

Again execute ls -lrth

<img width="1828" height="998" alt="image" src="https://github.com/user-attachments/assets/61f5c4d9-174a-423c-b403-8c6fee4fce6b" />

* The command to jump from bastion to any spoke server or any server.
```
ssh -i /root/keys/filename.pem username@<server-private-ip>
```
Note: in above command use PrivateKey file name instead of filename.
username is opc for linux
eg:

```
ssh -i locationOfFile.pem username@<Server-pvt-ip>
```
```
ssh -i /root/keys/privateKey.pem opc@10.0.1.25
```

<img width="1880" height="1004" alt="image" src="https://github.com/user-attachments/assets/c25a0bb9-06e6-4529-b03b-76cdf886f0c5" />

enter yes

<img width="1656" height="944" alt="image" src="https://github.com/user-attachments/assets/59a80ffa-0658-437d-be7a-36652e98370e" />

<img width="1918" height="982" alt="image" src="https://github.com/user-attachments/assets/6565cecc-46a7-4648-a073-29c32dc4c2be" />

* To exit from server type exit.

* So we have successfully jumped from Bastion to spoke server.



