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
<img width="1032" height="832" alt="image" src="https://github.com/user-attachments/assets/f355c1e7-81e4-40a5-b93e-f326a614b416" />

9. Again run the partion command and check the size

```
sudo parted /dev/sdb print
```
<img width="1815" height="1010" alt="image" src="https://github.com/user-attachments/assets/4716d945-ed2c-43f0-86f3-bf30fbc11743" />

10. Run lsblk and check the size of disk
<img width="1174" height="981" alt="image" src="https://github.com/user-attachments/assets/7026811b-7b4b-43e6-8339-54c212af30d2" />

11. Write the command to check the detailed info on the logical volume

```
lvdisplay -am /dev/mapper/vg_flip_app-lv_flip
```
<img width="1193" height="942" alt="image" src="https://github.com/user-attachments/assets/d56f8007-b077-4874-8239-2538b3a28da1" />

From the above the logical volume is still showing 100GB

12. Check the size of physical extent
```
pvdisplay /dev/sdb1
```
<img width="922" height="1020" alt="image" src="https://github.com/user-attachments/assets/ee6075ab-3eb3-4766-942c-93b272995b4d" />

13. To check the logical volume of the disk run command : vg display logical_volume_name

```
vgdisplay vg_flip_app
```
```
lsblk
```
<img width="923" height="689" alt="image" src="https://github.com/user-attachments/assets/95b11bbb-4f25-4d7e-be12-c45ad47694af" />

14. Now we need to extend the logical volume to the size of physical volume
cmd: lvextend -l +100%FREE /dev/mapper/volumegroupname-logicalvolumeName
```
lvextend -l +100%FREE /dev/mapper/vg_flip_app-lv_flip
```
<img width="1464" height="746" alt="image" src="https://github.com/user-attachments/assets/cf44b633-fa29-45ee-8fb6-53f3b301a80f" />

15. again check the logical volume size using vg display and lsblk 

<img width="1410" height="762" alt="image" src="https://github.com/user-attachments/assets/47e11bf6-228e-45d7-a2ce-857d04c6ce56" />

Now the Logical volume is extended to the new size.

16. Lets check the disk size in the mounted point. Execute df -h

<img width="1116" height="955" alt="image" src="https://github.com/user-attachments/assets/9b5b4c9c-1742-4c1f-a150-bafea43d1656" />

It still shows old volume size.

17. Resize the extent to the new size

Note: resize2fs is used to resize an ext2/3/4 filesystem after the underlying block device (like an LVM logical volume) has been resized.

```
resize2fs /dev/mapper/vg_flip_app-lv_flip
```
<img width="1255" height="1023" alt="image" src="https://github.com/user-attachments/assets/06c53c7b-14fe-4276-877f-59a73031761f" />

18. Rerun df -h to check the disk size and the mount point.
<img width="1178" height="878" alt="image" src="https://github.com/user-attachments/assets/0f3d381d-78d2-43fa-a9d3-74f1b5463770" />

Finally the block volume is resized to its new size.

