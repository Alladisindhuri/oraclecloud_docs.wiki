# Three Tier Architecture Setup

1. Create three Subnets in Flip_vcn

<img width="908" height="813" alt="image" src="https://github.com/user-attachments/assets/1e231c56-c338-47fc-b7f5-d6dfb0895e33" />

Security Lists:
For Flip_VCN, we need to create Internet Gateway and we need to attach it to the web subnet Route table.
Flip_Web_Subnet:



Flip_APP_Subnet:

* From Flip_APP_Subnet SL egress, the traffic goes to DB. So we should make sure the traffic is allowed out the subnet. Here in APP subnet Egress we are allowing all traffic, 0.0.0.0/0.

<img width="1919" height="863" alt="image" src="https://github.com/user-attachments/assets/8a2cc787-1168-4bd8-9f58-9fb3db08b845" />
<img width="1917" height="827" alt="image" src="https://github.com/user-attachments/assets/3f163929-b552-43ae-a025-7dd3a800629d" />
<img width="1918" height="866" alt="image" src="https://github.com/user-attachments/assets/e5839ce8-b151-4a8d-be94-d289fecb6c3c" />

Flip DB Subnet:

<img width="1916" height="870" alt="image" src="https://github.com/user-attachments/assets/5655e5b6-efe1-465b-ae58-6309cb16b449" />
<img width="1919" height="869" alt="image" src="https://github.com/user-attachments/assets/105c8491-b6ed-43da-88b8-85950f937841" />
