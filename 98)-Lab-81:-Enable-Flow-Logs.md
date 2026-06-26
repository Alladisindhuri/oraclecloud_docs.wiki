Flow Logs:

Open Virtual cloud networks.

Open the VCN.

Open subnet. Go to monitoring Tab.

<img width="1907" height="842" alt="image" src="https://github.com/user-attachments/assets/af513bd6-ee46-4b4b-b2c4-c588eb826043" />

In logs. in more actions. we have enable option.

<img width="1681" height="327" alt="image" src="https://github.com/user-attachments/assets/1079dd62-0176-4f71-91b5-8a37b3320922" />

To create Flow logs we need a Capture filter.

<img width="1497" height="785" alt="image" src="https://github.com/user-attachments/assets/f155083c-4559-4112-963e-445e16bb74e5" />

Steps to create Capture Filter:

* Click on Navigation menu. Click on networking-> Network Command Center. Click on Capture Filter.

<img width="1907" height="821" alt="image" src="https://github.com/user-attachments/assets/f6ba1a1c-4f54-488d-8ccb-d289ebe60171" />

<img width="1918" height="437" alt="image" src="https://github.com/user-attachments/assets/49dfe2df-d26a-4226-b06c-2ae8633ea33d" />

* Click on Create Capture button.

<img width="1912" height="852" alt="image" src="https://github.com/user-attachments/assets/fdf2e35a-d6f7-413f-8121-9108a1186f60" />

<img width="1912" height="862" alt="image" src="https://github.com/user-attachments/assets/2191a865-7aad-4a62-b8dc-ca920591791c" />

* Click on create.

<img width="1892" height="638" alt="image" src="https://github.com/user-attachments/assets/cf25df79-afbb-4e42-9766-c99f4e83ee03" />
<img width="1918" height="628" alt="image" src="https://github.com/user-attachments/assets/34c0e8da-b236-4a2d-9bdb-0fb8726c4638" />

* Copy OCID of the Capture filter

# Enable Flow Log

* Go to VCN-> Subnet-> monitoring-logs
* Click on Enable flow log
<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/8381491f-1877-43c7-8d78-e65099af1bc8" />
<img width="1913" height="832" alt="image" src="https://github.com/user-attachments/assets/cf2c5519-ac72-4744-a9b7-9308e3467b9a" />

* Click on Enable Log.

## Analyze logs
Click on Explore Log to analyze log.
<img width="1911" height="852" alt="image" src="https://github.com/user-attachments/assets/c5787175-c2ac-4cc4-bb3a-eae174dcb411" />

Click on explore with log search. Generally select for past 1hr. filter from the source and see if traffic is comming inside subnet or not.
<img width="1918" height="846" alt="image" src="https://github.com/user-attachments/assets/794b24f9-9652-4500-a719-791df95f42cd" />

If traffic is comming to subnet, then there is latency or no response then issue with OCI.

In custom metrics search for the source

```
data.sourceAddress="10.10.10.1"

If traffic is niot reaching spoke then check if the traffic is reaching hub.
If traffic is not reaching the hub then check if fast connect is working and check if there is any issue at onprem, whether the traffic is flowing from them.

If the traffic is not comming and issue is with fast connect they the issue will be with many sources from On prem not a single source. same with palo, if palo is not allowing traffic then many sources will be blocked at palo. beacuse palo will use a wider range to allow traafic they do not configure for a single IP.


<img width="1918" height="835" alt="image" src="https://github.com/user-attachments/assets/a6a3cca0-765c-461f-aa94-f2840058d669" />
