# Resizing Block Volumes

## Steps to Resize Block Volumes

1. Go to Storages -> Block Volumes -> 

<img width="1896" height="871" alt="image" src="https://github.com/user-attachments/assets/92560052-fecb-4ac0-8063-2e984d035274" />

<img width="1892" height="839" alt="image" src="https://github.com/user-attachments/assets/1fd7a2b9-dd1c-474b-93bb-a1e85f5930f6" />

<img width="1864" height="796" alt="image" src="https://github.com/user-attachments/assets/7779cfcd-42bc-4b28-af52-172454a2de5e" />
Copy the commands and use them in server

sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan

3. Login to the Server.

<img width="893" height="910" alt="image" src="https://github.com/user-attachments/assets/c67f1031-9e5f-41b6-9f46-d8e1f24660a1" />

4. Check the current size of the specific disk we want to increase
```
lsblk -ap /dev/sdb | head -2
```
<img width="784" height="328" alt="image" src="https://github.com/user-attachments/assets/9a5104f4-ae69-457f-a867-21f042bdd782" />

5. Now Execute the commands which we got from console to extend the volume.

sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan

edit above commands according to the path of the block volume in our server.

```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="896" height="992" alt="image" src="https://github.com/user-attachments/assets/6d764aee-d811-4d7f-97e6-8965d5ce3efe" />

<img width="909" height="895" alt="image" src="https://github.com/user-attachments/assets/ed0971b9-5d65-4c63-9da9-da29bad20a8b" />

<img width="747" height="665" alt="image" src="https://github.com/user-attachments/assets/de926667-f8cd-4055-8393-3b4657a96743" />

In the above image we can see now the physical volume of disk increased to new volume size(here 120GB), but logical volume is still 100G

6. Run this command to check the volume of specific disk

```
lsblk -ap /dev/sdb | head -2
```
<img width="863" height="298" alt="image" src="https://github.com/user-attachments/assets/8bacd0eb-73bc-4c9c-9267-5214429eb560" />

7. Execute below command to see the disk partition
```
sudo parted /dev/sdb print
```
<img width="843" height="473" alt="image" src="https://github.com/user-attachments/assets/f85a9c6b-8be8-4816-a96e-ca4912444db8" />

8. Increase the partion to new size

```
sudo growpart /dev/sdb 1
```

