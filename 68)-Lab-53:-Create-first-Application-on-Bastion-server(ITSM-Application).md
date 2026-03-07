# Create first Application on Bastion server(ITSM Application)

## Download and install Application into Application Server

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

<img width="1226" height="640" alt="image" src="https://github.com/user-attachments/assets/a62e5846-1488-4bfa-a2b3-6506ef88d0bb" />

5. Execute below command to start the service. Again check status.

```
systemctl start httpd
```
<img width="1893" height="758" alt="image" src="https://github.com/user-attachments/assets/232dec19-3c02-4f79-a7e2-e015c6535849" />


6. To enable the Service at boot command is

```
systemctl enable httpd
```

<img width="1283" height="421" alt="image" src="https://github.com/user-attachments/assets/4e53f2b2-ad85-4fd4-bb26-e69a09f0b9ac" />


