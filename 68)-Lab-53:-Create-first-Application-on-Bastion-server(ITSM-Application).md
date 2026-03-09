# Create first Application on Bastion server(ITSM Application)

## Create and Save Application file into Application Server

1. Open putty and login into the Bastion Server.

<img width="853" height="452" alt="image" src="https://github.com/user-attachments/assets/93c5f682-cde2-4fd0-9ceb-2931fe69d2b6" />

2. Install apache httpd into bastion server.( our Bastion is in Hub, it has public Ip & internet gateway. No need of NAT Gateway).

3. To install httpd. Commnand is

```
yum install httpd
```
<img width="917" height="1015" alt="image" src="https://github.com/user-attachments/assets/5319f998-289e-40e9-be8c-6f7bdf6ef31b" />

* Enter Y

<img width="921" height="1010" alt="image" src="https://github.com/user-attachments/assets/0f0e2c17-a856-4d10-81bd-d7d1994ca6a9" />

4. Again execute command to check if apache httpd is running, Stopped or failed.

```
systemctl status httpd
```

<img width="857" height="677" alt="image" src="https://github.com/user-attachments/assets/27dce717-621d-4f5f-9e02-adc95839e416" />

5. Execute below command to start the service. Again check status.

```
systemctl start httpd
```
<img width="1527" height="896" alt="image" src="https://github.com/user-attachments/assets/6f66fb56-a99c-4603-9f43-24b3c0f604f3" />

6. To enable the Service at boot command is

```
systemctl enable httpd
```

<img width="1283" height="421" alt="image" src="https://github.com/user-attachments/assets/4e53f2b2-ad85-4fd4-bb26-e69a09f0b9ac" />

## Steps to Install Application
1. Login to the web server( Here we are using bastion server as web server).
2. Go to html using below command

```
cd /var/www/html
```
<img width="803" height="505" alt="image" src="https://github.com/user-attachments/assets/1b02b7ca-0989-46bc-a367-e7d9200e2acc" />

3. Create index file

```
touch index.html
```
<img width="804" height="350" alt="image" src="https://github.com/user-attachments/assets/bd542655-6f1a-4baf-b103-151fee1d568c" />

4. Copy the web content and paste inside the index file.

```
vi index.html
```

<img width="1571" height="1016" alt="image" src="https://github.com/user-attachments/assets/e1a21724-0711-4087-9e2a-fb965781ea69" />

<img width="1388" height="1023" alt="image" src="https://github.com/user-attachments/assets/62cbb309-fefa-4a27-9ee2-289ad4beec4c" />

## Open the application in browser

1. Open the public Ip in the browser.

<img width="943" height="764" alt="image" src="https://github.com/user-attachments/assets/a9519a39-8b1b-4234-82d9-313216f56603" />

<img width="1901" height="1014" alt="image" src="https://github.com/user-attachments/assets/8d422f95-40b7-478e-9ac6-db2537badf4c" />

2. Application is not opening. We need to check internet gateway, Route rules and Security List.

<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/8ac557ad-be6b-4b53-bd00-529e6f583239" />

<img width="1914" height="867" alt="image" src="https://github.com/user-attachments/assets/89ac1d4e-3f5e-4c4d-bbd4-a990377b7b0d" />

<img width="1917" height="871" alt="image" src="https://github.com/user-attachments/assets/3d5d60e2-0acc-433d-bbb1-11d674c2c43e" />
 So Gateway, Route rules, Security list also allows port 80 on all Any source(0.0.0.0/0).

3. Lets check the OS firewall rules.

4. Run command systemctl status firewalld

```
systemctl status firewalld
```
<img width="1376" height="1027" alt="image" src="https://github.com/user-attachments/assets/d9090838-afc5-43c4-bcd7-736d5f21d44e" />

5. Check the ports allowed by firewall

```
firewall-cmd --list-ports
```

<img width="988" height="381" alt="image" src="https://github.com/user-attachments/assets/6d9a6cb9-816b-4c98-9576-fd3cf8e9b090" />


* List is empty so by default everything is denied.
6. Command to allow port

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```

<img width="987" height="415" alt="image" src="https://github.com/user-attachments/assets/48ccd86b-a7ff-4d55-bae0-477d6516ab3b" />

7. Restart firewall

```
systemctl restart firewalld
```
<img width="1058" height="423" alt="image" src="https://github.com/user-attachments/assets/8df6559e-f91c-49b9-baba-9292d229c1a1" />

<img width="868" height="379" alt="image" src="https://github.com/user-attachments/assets/10df6af9-f163-4aa3-b6aa-02a2fb0d0e9a" />

8. Again hit the ip in the browser.

<img width="1914" height="1006" alt="image" src="https://github.com/user-attachments/assets/afaf68c6-1770-43fe-8fe9-d4d9f94d6160" />

Application opened successfully.