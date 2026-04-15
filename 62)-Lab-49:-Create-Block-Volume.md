# Create Block Volume

## Steps to create Block Volume

1. Login to OCI

<img width="1907" height="877" alt="image" src="https://github.com/user-attachments/assets/468728a6-144a-4184-91cc-15d27cc222ae" />

2. Click on Navigational Menu -> Storage -> Block Volumes

<img width="1908" height="1016" alt="image" src="https://github.com/user-attachments/assets/a8b9d5e2-90fe-4956-b864-6c2d97afc81a" />

<img width="1907" height="863" alt="image" src="https://github.com/user-attachments/assets/a87cb2d7-d543-439f-ab78-a06416a2ad2b" />

3. Select the compartment where we have the instance. Click on Create Block volume.

<img width="1905" height="816" alt="image" src="https://github.com/user-attachments/assets/a2298a3e-d603-4ca1-ab26-331902b50e06" />

4. Also select the same AD as instance AD.

<img width="1908" height="864" alt="image" src="https://github.com/user-attachments/assets/e3985284-8488-4453-831d-9a1724c76cee" />

5. In Voume Select Custom and Select the minimum Volume Size as 100GB for Block Volume( Also remember to Select Boot Volume as 100 GB) otherwise create with volume mentioned by App team if requirement is more than 100GB. If they asked for minimum select 100GB.

<img width="1899" height="873" alt="image" src="https://github.com/user-attachments/assets/49c435ea-1b43-44ba-9127-e4b823a2e3af" />

6. Select the Backup Policy

<img width="1915" height="878" alt="image" src="https://github.com/user-attachments/assets/adf18901-69ef-4b54-8f13-94075297ad7e" />

7. Select Volume Encryption as Oracle Managed Keys. 

Volume encryption in block storage is used to protect data at rest. It ensures that if someone gains unauthorized access to the physical storage or raw disk blocks, they cannot read the data without the encryption keys.

<img width="1909" height="862" alt="image" src="https://github.com/user-attachments/assets/8ec73ab8-93cf-4ea1-b578-32d0db9d9f50" />

8. Click on Create Block Volume.

<img width="1916" height="859" alt="image" src="https://github.com/user-attachments/assets/8aac8663-6761-433b-be2b-8446533861e0" />

<img width="1915" height="871" alt="image" src="https://github.com/user-attachments/assets/b510c605-c3fd-4342-86ff-e9787db0ec3a" />


## Steps to Attach Block Volume
1. Click on Attached Instances. Click on Attach to instance.

<img width="1919" height="872" alt="image" src="https://github.com/user-attachments/assets/7a99fa38-e792-4ada-991b-d970f9fc6da7" />

2. Click on ISCSI. It is a common standard it can be used for all Linux OS types (Red HAT Linux, Oracle Linux etc). Para virualized is only used for only Oracle Linux. Click on always Read/Write. Donot use shared access( we never shared Block volume)

<img width="1912" height="866" alt="image" src="https://github.com/user-attachments/assets/d8949ace-167e-46f2-afd7-13c72903b798" />

3. Select the instance.

<img width="1919" height="865" alt="image" src="https://github.com/user-attachments/assets/d30a5367-6970-4d13-b320-ab223374ad0d" />

4. Click on Attach.

<img width="1910" height="855" alt="image" src="https://github.com/user-attachments/assets/749f5053-7cf9-4a63-8d21-00ccbb1e470d" />

## iSCSI volume provisioning with LVM(Logical Volume Management)

1. Login to the spoke instace by using jump Server.
```
ssh -i /root/keys/privateKey.pem opc@10.0.1.25
```

<img width="1386" height="1020" alt="image" src="https://github.com/user-attachments/assets/f721744c-828d-495e-ad27-1ade04dcc995" />

2. In the spoke/app server go to the root.

<img width="871" height="91" alt="image" src="https://github.com/user-attachments/assets/c004adc0-7ad1-4aad-8dbb-c3d49c155579" />

3. Execute lsblk to see the list of block devices
{ Note: lsblk stands for list block devices.
```
lsblk
```
It reads kernel information about all block devices (disks, partitions, LVM volumes, loop devices, etc.).

It does not access the data on the disks; it only queries the block device metadata.}

<img width="1042" height="517" alt="image" src="https://github.com/user-attachments/assets/50090d9d-b777-4a18-821c-9e1d3af13ab8" />

4. By the above image we can see only boot volume is present no block volumes is attached.

5. Copy the ISCSI commands from the attached instances.
 Go to Block volumes -> click on Block volume you have created -> click on attached instances -> click on more actions ->click on iSCSI IPv4 commands & information.

<img width="1906" height="860" alt="image" src="https://github.com/user-attachments/assets/c5c86cf1-9dbb-4892-815b-c601fcce60b7" />

6. Copy the commands and paste in the putty.

<img width="787" height="775" alt="image" src="https://github.com/user-attachments/assets/94004faf-86f5-4818-81f7-c1546c9b6946" />

<img width="1579" height="602" alt="image" src="https://github.com/user-attachments/assets/6826b24c-81a0-44ef-a602-fa34ecca963e" />

7. Again run the command lsblk to see the difference in the attached block devices.

<img width="1919" height="870" alt="image" src="https://github.com/user-attachments/assets/c36c0c7f-0d62-4d23-85b4-08f9b78a6311" />

8. We can see a block volume of 100GB which we have created is now showing in the flip-server.

9. Execute 
```
df -h
```
<img width="1746" height="981" alt="image" src="https://github.com/user-attachments/assets/0fe27eb5-3e6b-4edd-a53e-52173cef5550" />

* Current Disk State Summary

sda → Boot volume (already partitioned and mounted)

sdb → Attached block volume (raw, unconfigured)

>  What This Means

* sdb is a newly attached block volume

* It is currently a raw disk

> It does not have:

 * A partition

 * A filesystem

 * A mount point

The operating system can see the disk, but it is not usable yet

> df -h command:
```
df -h
``` 
only displays mounted filesystems

Since sdb:

* Is not formatted

* Is not mounted

* It will not appear in df -h

The attached block volume (sdb) is currently a raw disk without partition, filesystem, or mount point. Since it is not mounted, it does not appear in the df -h output.

### Formatting and mounting the block voulme sdb disk
 
1. Execute
```
fdisk /dev/sdb
```

<img width="1487" height="1016" alt="image" src="https://github.com/user-attachments/assets/0f4fc8ed-c2c3-4cbe-9c1b-7b43bd7054b4" />

2. enter m for help

<img width="849" height="1011" alt="image" src="https://github.com/user-attachments/assets/f81811d4-1bec-4b29-9d73-270d73f07709" />

3. Enter n for new partition.

<img width="848" height="1011" alt="image" src="https://github.com/user-attachments/assets/c634ec68-d993-4410-8b42-0e7b57ea3849" />

<img width="784" height="1016" alt="image" src="https://github.com/user-attachments/assets/053575e7-5c2d-4153-b868-cc3b99ed3bfb" />


4. Enter p since we are partitioning for first time and then enter 1 for one partion. {use e for extending}

<img width="1298" height="998" alt="image" src="https://github.com/user-attachments/assets/75f3f3a0-b69f-4f05-a24b-07ad8a20e097" />

5. Press enter for default value and then again hit enter.

<img width="1493" height="1017" alt="image" src="https://github.com/user-attachments/assets/05cb335c-5345-46e2-886e-44f2e5edaabb" />

6. Now to Save and Exit, enter w

<img width="1067" height="1017" alt="image" src="https://github.com/user-attachments/assets/97a075b8-9190-4d90-bfa8-8ed2f9bbefe6" />

### Steps to Create Physical Volume

1. To create physical volume. Execute 
```
pvcreate /dev/sdb1.
```
<img width="945" height="1023" alt="image" src="https://github.com/user-attachments/assets/a31e068f-a883-480d-ab76-827708af6561" />

2. For Verfication, execute 
```
pvdisplay /dev/sdb1
```
<img width="1507" height="1021" alt="image" src="https://github.com/user-attachments/assets/0c463f4a-2b2b-4910-bec8-9919ad9fcee6" />

### Steps to create Volume Group

1. To create voulume group, execute vgcreate name/dev/sdb1

```
vgcreate vg_flip_app /dev/sdb1
```

<img width="1394" height="1017" alt="image" src="https://github.com/user-attachments/assets/c5c12efe-f007-4660-a9dd-b34780da10e2" />

2. To display, execute vgdisplay name-of-vg-group

```
vgdisplay vg_flip_app
```
<img width="1195" height="1020" alt="image" src="https://github.com/user-attachments/assets/6a3de96a-6568-4011-b4ca-4c304b74f78f" />

In the above it shows the PE size and VG Size. PE is the smallest extent of Storage. 

3. Now Command to create logical volume. Execute lvcreate -l VGsize_number -n logical_volume_name volume_group_name
say if VG size = 12759

```
lvcreate -l VGsize_number -n logical_volume_name volume_group_name
```

```
lvcreate -l 25599 -n lv_flip vg_flip_app
```

<img width="909" height="1027" alt="image" src="https://github.com/user-attachments/assets/a1b99834-96fa-403e-a058-730c4b6c2918" />

4. Execute lsblk to check the disk blocks. Now it shows the created logical volume.

<img width="840" height="1008" alt="image" src="https://github.com/user-attachments/assets/63add4e0-678f-4382-825d-cf45e5e70bcb" />

5. To check the details of the logical volume created.

```
ls -l /dev/mapper/volumeGroupName-logicalVolumeName
```

```
ls -l /dev/mapper/vg_flip_app-lv_flip_bv
```
<img width="1044" height="1019" alt="image" src="https://github.com/user-attachments/assets/8d17c48a-0508-403f-b0bf-d1f585f4759e" />

6. Format the logical volume.
mkfs.ext4 /dev/mapper/volumeGroupName-logicalVolumeName

```
mkfs.ext4 /dev/mapper/vg_flip_app-lv_flip_bv
```

<img width="1358" height="1017" alt="image" src="https://github.com/user-attachments/assets/1c299e20-7428-4ab9-a787-cacd56fef23b" />

### Mount the logical volume

1. Create a directory(folder). Now we mount the created logical volume here. So we are converting the directory as a drive.

```
mkdir /flip
```

<img width="839" height="543" alt="image" src="https://github.com/user-attachments/assets/b1e9a1dc-421c-4bb3-9804-1450369872bd" />

2. We have created a flip directory at mount point /

<img width="844" height="542" alt="image" src="https://github.com/user-attachments/assets/045b7a6e-117b-4e2c-8a9b-570a9e95b7bb" />

3. Mount the logical voulume to the directory we created(i.e /flip) by using mount -t ext4 /dev/mapper/vgGrpName-lvName /mountPoint

```
mount -t ext4 /dev/mapper/vg_flip_app-lv_flip_bv /flip
```
<img width="1172" height="1017" alt="image" src="https://github.com/user-attachments/assets/88379e90-26a7-45f8-bf01-4bb5b7116c0d" />

4. Execute df -h to see if the logical volume is mounted to the mount point i.e here /flip
```
df -h
```

<img width="920" height="303" alt="image" src="https://github.com/user-attachments/assets/a8a5ad41-ef35-40e7-8db8-71b15ea74f74" />

5. To attach the block volume permenantly. we need to add this to etc files. So first take backup of the system files i.e fstab file

6. Go to the directory. Copy the file we want to backup.
```
cd /etc
```
```
ls -lrth fstab*
```
```
cp -pr fstab fstabBackup
```
<img width="798" height="507" alt="image" src="https://github.com/user-attachments/assets/b3fc958a-9249-4700-ae91-67fdab33f096" />

<img width="582" height="149" alt="image" src="https://github.com/user-attachments/assets/269ea020-a771-432a-a129-5b3d8694bb55" />

now we successfully backup the file fstab

7. Now edit the fstab file. Append the command to permenantely attach the block volume.

```
vi /etc/fstab
```

<img width="1164" height="1027" alt="image" src="https://github.com/user-attachments/assets/e8c871b3-3fa8-4c36-8320-1607236c65d6" />

In the last line add the following command

/dev/mapper/groupVolumeName-logicalVolumeName /MountPoint ext4 defaults,_netdev,nofail 0 2

```
/dev/mapper/vg_flip_app-lv_flip_bv /flip ext4 defaults,_netdev,nofail 0 2
```

<img width="1004" height="1014" alt="image" src="https://github.com/user-attachments/assets/5dd4781a-8c7c-44d5-85fa-07f6bfdba19f" />

8. I login in to the session again and connected to flip-server through bastion server. Executed df -h, it is showing the block volume

<img width="799" height="379" alt="image" src="https://github.com/user-attachments/assets/bca6c239-32bc-4de3-b47a-3363093ff394" />