# Steps to Detach Block Volume

1. Login to Server.
2. Identify the volume inside the server. Execute 
```
lsblk
```
<img width="990" height="325" alt="image" src="https://github.com/user-attachments/assets/81017e44-1b81-48e4-8b85-87d30bf1182d" />

3. Check if it's mounted. Execute 
```
df -h
```
<img width="993" height="499" alt="image" src="https://github.com/user-attachments/assets/1a9edd65-f505-4825-9dc7-40fdcd0656e4" />

4. Stop applications using it.
```
sudo systemctl stop <service_name>
```
Skipping this step since no applications are using this block volume

5. Flush pending writes (very important). [Ignore no applications are running or using now.]
```
sync
```
6. Unmount the filesystem. sudo umount /mount/point

```
sudo umount /flip
```
<img width="817" height="287" alt="image" src="https://github.com/user-attachments/assets/6e2a1b97-2b2d-419c-80d6-70eba43ce1ba" />

We are not seeing the /flip anymore. So the block volume is successfully unmounted.

Now Detach in the console.

1. Go to the Storages-> Block Volumes -> Go to the Block Volume. Click on actions and click on Detach from instance.
<img width="1910" height="843" alt="image" src="https://github.com/user-attachments/assets/9372f985-10a9-4710-8788-72aa657c1608" />

<img width="1892" height="802" alt="image" src="https://github.com/user-attachments/assets/86af119e-2280-4f3c-8d99-30c4949a175e" />

Need More info i=on these:
sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:7076c9bc-49f8-46e0-9a82-f3c49499aa4e -p 169.254.2.2:3260 -u
sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:7076c9bc-49f8-46e0-9a82-f3c49499aa4e -p 169.254.2.2:3260

169.254.2.2:3260

iqn.2015-12.com.oracleiaas:7076c9bc-49f8-46e0-9a82-f3c49499aa4e

<img width="1919" height="771" alt="image" src="https://github.com/user-attachments/assets/2d0f763e-84c7-4e3e-8135-9068a56155fb" />
<img width="1919" height="833" alt="image" src="https://github.com/user-attachments/assets/041debc0-9fde-4e60-b839-6b03976626de" />

After Detaching the volume. Now Terminate the volume if it is not necessary.
<img width="1919" height="787" alt="image" src="https://github.com/user-attachments/assets/5cadc662-7416-4d41-a363-151fecb19ea2" />

* Click on Actions and Click on Terminate.

<img width="1914" height="871" alt="image" src="https://github.com/user-attachments/assets/1352ae1a-a985-456c-8259-e91fd78ddddf" />

<img width="1854" height="796" alt="image" src="https://github.com/user-attachments/assets/28c308f8-f65a-4cc4-8687-cb4cfae25c24" />
<img width="1915" height="813" alt="image" src="https://github.com/user-attachments/assets/f4b0593e-93f4-4ebe-a340-bbfcbb7c3152" />
