# Point to Point Flow

## Scenario User cannot SSH into a VM

### Case 1: If issue is with IP & port configuration mismatch

#### Gather Information

Ask:

Source IP
Destination VM IP
SSH port (22 or custom port)
Source location:
User laptop
On-prem server
Azure
AWS
Another OCI VCN

Remember to SSH into another VM, Source IP must be a Private IP. We cannot give access to a public IP to login into our Private VM which will be a Security issue.

Troubleshooting:

1. Check if Instance is Running: Go to OCI, Search in OCI with the Source IP and click on the instance and check the status of the Instance. It should be running. If it is Stopped/ Stopping/ Terminated -> then SSH will not work.

2. Check instance is reachable:

* Ask user to check ICMP connectivity if there are allowed. ( In some orgs ICMP is not allowed. Lets consider it is allowed and should be configured).

cmd: ping ip

Result: Ping worked.

* Ask user to telnet test.

cmd: telnet IP port

Result: Failed

3. Verify the Network Path Analyser:

in OCI console give Source IP, Destination IP and Protocol and Port. Since ping worked i will check the TCP protocol with the Port( mostly 22).

Since Ping working earlier the network connections like RT and Gateways are proper. So the issue may be with SL rules i.e with IP and Port combination in Ingress Rules.

4. Lets consider two scenarios here

* In Security list in Ingress, TCP rule with IP and port combination is wrong.
So the SSH is not working. Fix the issue by adding the Correct IP and Port Combination. Now Again ask the user to telnet test. It should work. If still not working then there may be an issue in VM Firewall as well.

* For the above scenario continution/ If the SL rules are good with IP and Port combination. Then we need to check the VM OS Firewall rules.
Check if firewalld is running in VM.
```
Sudo systemctl status firewalld
```
Below are few firewalld commands.
```
Sudo systemctl start firewalld
Sudo systemctl enable firewalld
Sudo systemctl stop firewalld
Sudo systemctl disable firewalld
```

* Check if the Port is open in OS level.
 cmd: 

```
firewall-cmd --list-all
```
* If Port is blocked then add the Port.

cmd:

```
sudo firewall-cmd --permanent --add-port=80/tcp
```
* if the Firewall or SL is issue. Now SSH should work.

#### Case 2: If SSH is not installed or Enabled.
Follow the above steps in Case 1 and consider everything is working in above steps

```
systemctl status sshd
```
if it is Inactive. enable it.

#### Case 3: Firewall block at Palo VM

Follow the above steps in Case 1 and consider everything is working in above steps

* Now as thefre is no issue in sshd service.

* Ask palo Team if they traffic for IP and port combination is allowed in their Security list/ Firewall rules.

Expected: Traffic is blocked.
Fix: Allow the CIDR and Port combination and SSH should work.

Case 4: Check if I can SSH into it.
Login to the VM and do telnet IP Port, If this work then issue it with any of the below cases. Otherwise if you also cannot connect. Check if the VM is hung.

a) For Hung VM

You may see:

* No response
* Frozen screen
* Kernel panic messages

b) Check OCI Monitoring Metrics

Look at:

* CPU Utilization
Normal -> 20%-50%
Suspicious -> 100% for a long period.

* Could indicate:

* Infinite loop
* Runaway process
* Application consuming CPU

c) Network Metrics

* If normally: 50 Mbps and suddenly: 0 bps

* while instance is Running Could indicate:

-> OS frozen

-> Network service down

d) Check Memory

free -h

Example:

Memory Used: 100%
Swap Used: 100%

* System may become unresponsive.

e) Check Disk Space
df -h

If:

100%

on /

SSH may stop working.

Case 5: If the User is from Outside the cloud(OCI) then check the connectivity between the OCI and source( other Cloud/ On-prem)

* everything in above cases works good/no issues.
* Check from which team the source is from, other cloud / On-Prem.

* check the respective Fast connect Connection to cloud. If Ping is working this should be good. If Ping is not working or Blocked by default and Telnet IP port is not working then definetly check this.

* If there is any configuration issue in source Network like IP and port mismatch. Fix it to solve the issue.

Case 6: If there is no issue in with his Laptop. Ask him connect with his Orgs IT team to see if laptop firewall is blocking the connection.
