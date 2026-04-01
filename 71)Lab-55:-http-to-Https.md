
## Steps to Generate certificate for Application
1. Login to the flip server.

2. Install java in instance.

```
sudo -i yum install java
```
<img width="1907" height="1018" alt="image" src="https://github.com/user-attachments/assets/0440e09e-0ece-4166-ba76-684de0575a30" />

3. Enter y

<img width="1909" height="1020" alt="image" src="https://github.com/user-attachments/assets/f132cca7-769e-44bf-87eb-81c95251d913" />

4. Create a directory keytool.

<img width="794" height="241" alt="image" src="https://github.com/user-attachments/assets/e5045b65-cb46-471d-926e-e13ee12b6f88" />

<img width="803" height="664" alt="image" src="https://github.com/user-attachments/assets/42895e0a-9f93-424e-8d66-9fa86c2fbbeb" />

5. Run below command, inside the keytool directory.

```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks
```

6. Provide the required details. first name and last name. firstname.lastname -> like learn.orgddomain name like learn.oracale.com, chat.google.com etc.
<img width="1880" height="1015" alt="image" src="https://github.com/user-attachments/assets/66a8a434-5ae9-47de-add7-60c60bcb94b2" />

7. Check files in keystores

```
ls -lrth
```
<img width="1021" height="185" alt="image" src="https://github.com/user-attachments/assets/73a311e4-ec45-4bb9-b2bf-b4d06791a9bf" />

8.Now we Check the generated key. Run below command

```
keytool -list -keystore keystore.jks
```

<img width="1466" height="393" alt="image" src="https://github.com/user-attachments/assets/999fccaf-6ea7-4f0e-9671-a0073f216ef9" />


9. To see more details of the file, execute below command

```
keytool -list -keystore keystore.jks -v
```
<img width="1170" height="811" alt="image" src="https://github.com/user-attachments/assets/72c2fb4a-a10a-42bc-a2c9-7d2de26f2fa8" />

## Steps to Generate CSA

With the private key now generated, we'll use it to create a CSR (Certificate Signing Request) file. This final file must be provided to the certificate authority to obtain the certificate.
1. Execute the following command to generate the CSR file

```
keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks
```

<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/403e07b3-f0f6-4ec2-8d43-71a0e95ecf63" />

<img width="1165" height="181" alt="image" src="https://github.com/user-attachments/assets/fd49abd8-24d8-44f8-8999-e321e2c89185" />

2. We can see a new file certreq.csr is added to keytool directory.

3. Read the file by using cat command

```
cat certreq.csr
```
<img width="1206" height="541" alt="image" src="https://github.com/user-attachments/assets/3bb17784-86f0-45cc-a233-6a8708acf064" />

## Generating a certificate in ZeroSSl

Since we are practising, we are using a free certificate provider. In a real-world scenario, companies other certificate providers(digicert,Let's Encrypt (free), GoDaddy, GeoTrust, and ZeroSSL.)

<img width="1911" height="860" alt="image" src="https://github.com/user-attachments/assets/1b5ec25d-4772-4b60-8b42-816af8da3207" />

1. Create an account.Click on Next

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/67ebeee5-9a6b-4edd-8c92-b3043351fb48" />

2. Click on Skip for now.

<img width="1908" height="858" alt="image" src="https://github.com/user-attachments/assets/0c64079c-aa22-4d3a-acb2-fc4b3113b098" />

3. Click on New SSL certificate. Enter the Domain name. Click on Next.

<img width="1912" height="956" alt="image" src="https://github.com/user-attachments/assets/d5dd5e32-d574-4aa5-a4fc-a648ee545a02" />

4. Select validay as 90 days.

<img width="1897" height="863" alt="image" src="https://github.com/user-attachments/assets/28e4f908-f90a-4ba8-88a5-222a9dd621fa" />

5. Remove add ons since we are practising.

<img width="1916" height="859" alt="image" src="https://github.com/user-attachments/assets/36ba50dd-ee45-4541-8ef6-54b13aae7ee9" />

6. Disable auto generate CSR.

<img width="1897" height="867" alt="image" src="https://github.com/user-attachments/assets/b598ba9f-334f-4992-89e2-52c7817f7ba9" />
7. Enable Paste Existing CSR button and paste CSR which is obtained while creating CSR certficate.
<img width="1872" height="831" alt="image" src="https://github.com/user-attachments/assets/4260702e-8832-4f8f-aba3-6686fe0e257b" />

8. Click on Next.

<img width="1900" height="867" alt="image" src="https://github.com/user-attachments/assets/cb7e5feb-f39f-4281-84cf-1f6c35603f6f" />

9. Select DNS (CNAME) option. 

<img width="1908" height="862" alt="image" src="https://github.com/user-attachments/assets/d59e0c42-736d-4489-a999-fcb84fa5b330" />

10. Use the Name and Point To 
Name: _B55949961B63EB370F120214B98F11D7.ticket.sindhuri.co.in

Point To: 01C893A4AF691BDF7F735BD6DD791951.BDFE6E0E378A7C0772A8ADB909F8E2E3.3e54ba4c9ea8ff6.comodoca.com

## Verify the Domain

1. Go to Go Daddy.com and visit your profile.

2. Click on Domain.Click in DNS

<img width="1889" height="855" alt="image" src="https://github.com/user-attachments/assets/847e2c60-1147-47f7-adbb-497dae078993" />

3. Click on add New Record.

<img width="1892" height="852" alt="image" src="https://github.com/user-attachments/assets/5d21d063-c7dd-4fe8-a2fb-53c11fd9b722" />

4. Click on CNAME. enter the Name(Name) and Value(point To) obtained in ZeroSSL. Select TTL custom and 3600.

<img width="1903" height="868" alt="image" src="https://github.com/user-attachments/assets/257c7f3a-e814-4aee-960b-bf91d9359d8c" />

<img width="1918" height="861" alt="image" src="https://github.com/user-attachments/assets/1ab1eeaf-9e48-4cc2-8888-904a57623a3f" />

5. Again go to ZeroSSL.

<img width="1919" height="885" alt="image" src="https://github.com/user-attachments/assets/43956ff5-777c-4c08-aa25-a3b0b1b82c1b" />

6. Click on Next step.

<img width="1909" height="862" alt="image" src="https://github.com/user-attachments/assets/6fe0d7ec-8858-49df-95be-4f448193e5a3" />

7. Click on Verify Domain.

<img width="1916" height="855" alt="image" src="https://github.com/user-attachments/assets/00f64ce5-c8e0-4ba8-a515-42b8acdda1ff" />

8. Click on Download certificate and dowload it in default format.

<img width="964" height="458" alt="image" src="https://github.com/user-attachments/assets/646ea0b7-d339-4b37-869f-10de301665d1" />

9. Open Putty.

10 Execute below command

```
keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -srcstoretype jks -deststoretype pkcs12
```
<img width="1571" height="86" alt="image" src="https://github.com/user-attachments/assets/c775b0b7-c47e-4111-8f94-8cc28fac5971" />

11. Enter Password.

<img width="1609" height="178" alt="image" src="https://github.com/user-attachments/assets/77f5a3d9-ee20-4a28-8b83-7337f8c308f5" />

12. A new file is created keystore.p12

<img width="1567" height="302" alt="image" src="https://github.com/user-attachments/assets/c13dfef5-c09c-40eb-8314-9a7eae69ab20" />

13. Execute below command.
```
openssl pkcs12 -nodes -in keystore.p12 -out keystore.pem
```

<img width="961" height="144" alt="image" src="https://github.com/user-attachments/assets/ea410dde-fe96-4c45-b4b4-dcc438c15b28" />
<img width="596" height="149" alt="image" src="https://github.com/user-attachments/assets/8317cfb9-a30d-4513-a141-291bf790f68f" />

14. View the contents in keystore.pem. It gives public and private key.
```
cat keystore.pem
```
<img width="750" height="1019" alt="image" src="https://github.com/user-attachments/assets/a95e0a54-0ca4-4c9c-91d0-f576eacf11a7" />

## Add certificates in Load Balancer

1. Open Load balancer.

<img width="1911" height="865" alt="image" src="https://github.com/user-attachments/assets/18414bab-03de-4fb3-a3c2-22e12761a9d6" />

2. Click on Certificated and ciphers

<img width="1912" height="867" alt="image" src="https://github.com/user-attachments/assets/f9c2ed73-2625-472b-89e6-c449fb9bbb0b" />

3. Click on Add Certificate in Load Balancer Manager Certificates

4. Give name and upload SSL certificate file.

<img width="1912" height="867" alt="image" src="https://github.com/user-attachments/assets/72c19376-1b2b-4151-9b21-4e656957bbc6" />

5. Now enable Specify CA Certificate and Specify Private key. Upload CA bundle file and paste the private key from Putty.

<img width="1910" height="836" alt="image" src="https://github.com/user-attachments/assets/805ef6d5-2098-478e-9adc-b9b23d5a037d" />

6. Click on ADD Certificate.

<img width="1919" height="866" alt="image" src="https://github.com/user-attachments/assets/66feca5f-64a9-4dfd-8faa-0d3f207fa492" />

<img width="1911" height="877" alt="image" src="https://github.com/user-attachments/assets/44703ba3-8568-4f1b-8033-1a73cacc0f51" />

## Change the Listner and load balancer ports to 443.

1. Click on Listener. Click on Edit.

<img width="1918" height="868" alt="image" src="https://github.com/user-attachments/assets/eb8e7013-b795-4e49-af88-c9d18480342e" />

2. Click on https protocol and port as 443. Save

<img width="1915" height="860" alt="image" src="https://github.com/user-attachments/assets/3b0a6cd5-475c-424b-9a6b-b81dd932f9f0" />

<img width="1917" height="828" alt="image" src="https://github.com/user-attachments/assets/313a45da-b895-4c2c-95bd-1548696d6dc8" />

<img width="1908" height="862" alt="image" src="https://github.com/user-attachments/assets/ca79440f-6497-4ee8-8760-ceff81b8eb9b" />

3. Update the Security list of Web subnet.

<img width="1916" height="876" alt="image" src="https://github.com/user-attachments/assets/116cbb80-02ff-4d22-bc28-4a65ac4f38f3" />

<img width="1919" height="867" alt="image" src="https://github.com/user-attachments/assets/53c63b12-c120-4302-817a-c08a7f90408b" />

<img width="1906" height="864" alt="image" src="https://github.com/user-attachments/assets/fdeb324e-2bee-47e1-af14-4a5c85a73dcc" />

4. Now open the Application

<img width="1919" height="964" alt="image" src="https://github.com/user-attachments/assets/371d6e71-4d61-4613-93df-1271bf9e6e66" />

<img width="1919" height="879" alt="image" src="https://github.com/user-attachments/assets/7ea76c1b-7b57-405e-bdab-a1ebc4f90bcf" />

<img width="1480" height="163" alt="image" src="https://github.com/user-attachments/assets/bc992f91-4090-493d-ab71-a18e17c9738d" />

<img width="1912" height="974" alt="image" src="https://github.com/user-attachments/assets/9a12632a-209d-48ec-ae3c-e79f6ab1e720" />

Click on Advanced and click on proceed.

<img width="1904" height="861" alt="image" src="https://github.com/user-attachments/assets/93db7264-4fe7-4bb2-9b6c-dcd8b12d0ebb" />

<img width="1918" height="972" alt="image" src="https://github.com/user-attachments/assets/42cae3cd-9a64-49e5-89db-ebe6ce72de8f" />

5. Open Go Dadday.com and Add the A name.

<img width="1472" height="115" alt="image" src="https://github.com/user-attachments/assets/98395f59-db1f-41de-8685-858f4cfb011c" />

<img width="1902" height="960" alt="image" src="https://github.com/user-attachments/assets/9584ec0d-1ca7-42da-8499-9b818c40bc0c" />

<img width="1432" height="366" alt="image" src="https://github.com/user-attachments/assets/0489365a-1901-4661-a0d1-fa578c9c9492" />

 ## Verify DNS

1. Open Command prompt in windows. type nslookup DNS.domainname

<img width="1459" height="747" alt="image" src="https://github.com/user-attachments/assets/0ffabdec-207d-4c7a-b85c-b0f4d63bfea8" />


