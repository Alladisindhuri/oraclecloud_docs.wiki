# Upload and download application data from object storage

Objective: To configure and use the OCI CLI on the application server to upload application files or backup data to OCI Object Storage for secure storage and backup.

## Stepa to connect to object storage through instance

1. Login to Spoke Server through Bastion server.

<img width="794" height="411" alt="image" src="https://github.com/user-attachments/assets/8c414363-737f-433f-820b-3a78c4733c29" />

2. Create a Directory/folder "scripts".

```
mkdir scripts
```
<img width="784" height="453" alt="image" src="https://github.com/user-attachments/assets/f5353453-597e-4149-b13a-30b8fc45a9d3" />

3. Create some files inside that directory/folder. 
Note: In real time application data will be there in files. For lab we are creating some random files.

<img width="610" height="311" alt="image" src="https://github.com/user-attachments/assets/f29a667d-83aa-4fad-afda-3c6e4f420bc1" />

```
touch filename.ext
```
<img width="797" height="613" alt="image" src="https://github.com/user-attachments/assets/a7000ef1-8c3d-43e5-8ad8-bf5ba6481e7c" />

3. Zip the files in the folder. command is tar -cvf filename FolderName
```
tar -cvf zipfileName folderName
```
```
tar -cvf scripts06032026 scripts
```
<img width="793" height="598" alt="image" src="https://github.com/user-attachments/assets/98e4ba92-c52b-4ad8-a96f-5d883c87937f" />

Note: To unzip files command is tar -xvf zipfileName folderName

```
tar -xvf ZipfileName foldername
```

```
ls -lrth
```
<img width="782" height="598" alt="image" src="https://github.com/user-attachments/assets/48b3ee9a-0e2a-458c-b6fc-d992bc701704" />

4. Run OCI CLI command to send the file to bucket.

```
oci os object put -bn Test-bucket --file scripts01012025.tar
```

<img width="915" height="597" alt="image" src="https://github.com/user-attachments/assets/aea76715-4b06-4682-9937-0ffada1202fd" />


