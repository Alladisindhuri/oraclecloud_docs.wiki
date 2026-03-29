# OCI -Azure interconnect

## Fast Connect

## Express Route

Steps to configure Azure:

###  Firewall / NSG

1. Add NSG rule to allow traffic from OCI.

<img width="1908" height="872" alt="image" src="https://github.com/user-attachments/assets/c6b69208-21ee-4763-912f-4857d0ed32c4" />

2. Add a inbound rule in Azure to Allow traffic from OCI hub public subnet.

<img width="1910" height="865" alt="image" src="https://github.com/user-attachments/assets/2183fe6c-8c42-447e-908f-b77da6a8e87f" />

### Gateway(Virtual Network gateway)

1. All Services -> Networking -> Hybrid Connectivity -> Virtual Network gateway

<img width="1703" height="867" alt="image" src="https://github.com/user-attachments/assets/2c0d2d65-c96a-4705-81ba-3ea595bc276f" />
<img width="1905" height="873" alt="image" src="https://github.com/user-attachments/assets/edd1b1b8-4ebd-4433-abb9-89fd1461c3b7" />
<img width="1113" height="867" alt="image" src="https://github.com/user-attachments/assets/0c5ed862-b713-47ed-a6da-de8998d5cfbf" />
<img width="747" height="860" alt="image" src="https://github.com/user-attachments/assets/901f581d-7621-469f-9b43-c115f208f4be" />
<img width="1919" height="879" alt="image" src="https://github.com/user-attachments/assets/431e2331-ed9e-4596-84f1-3a0fb1aee8e1" />
Error came because there is not Gateway subnet in  Hub_Vnet.( We need a Dedicated Subnet to create Virtual Network Gateway)
<img width="1915" height="872" alt="image" src="https://github.com/user-attachments/assets/9cf58693-1538-44ea-be27-019e3cbd5c31" />
<img width="1910" height="864" alt="image" src="https://github.com/user-attachments/assets/4928059b-08c2-41d9-9a68-22aae82694ee" />
<img width="1911" height="868" alt="image" src="https://github.com/user-attachments/assets/f1568eab-eff6-4e2a-b922-c606b8247310" />
<img width="1665" height="874" alt="image" src="https://github.com/user-attachments/assets/6853392d-e149-402f-8405-5c173abd5678" />
<img width="978" height="873" alt="image" src="https://github.com/user-attachments/assets/f7b00afa-785d-42d8-b741-36fa7d7dd11b" />
<img width="1919" height="833" alt="image" src="https://github.com/user-attachments/assets/1f1fbc3b-7d4f-4de4-9306-5c94a7e4f881" />
<img width="1919" height="717" alt="image" src="https://github.com/user-attachments/assets/e48ace17-02ce-422e-a58e-5e352c469f50" />

### Express Route Circuits



## Steps to Configure OCI

### Security List
1. Add Security list rule to allow traffic from Azure

2. 

### Gateway(DRG attachment)

