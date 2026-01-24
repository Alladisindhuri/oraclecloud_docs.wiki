# Network Path Analyzer Validation
## Objective
The objective is to validate and verify network connectivity from the Hub to Spoke subnets and between Spoke subnets (Flip and Skillup) using the OCI Network Path Analyzer.

Network Path Analyzer is used to analyze the end-to-end traffic path through the DRG, including route tables, security lists, and network security groups, to confirm that traffic is correctly routed and permitted according to the configured Hub-and-Spoke architecture.

This validation helps identify routing gaps, security rule misconfigurations, or blocked traffic paths, ensuring reliable and secure Hub-to-Spoke and Spoke-to-Spoke communication.

### Prerequisites: 

1. IAM Policy(Network Path Analyzer)
2. Valid Network Architecture in Place:

The following resources must already exist:

> Hub VCN

> Flip and Skillup Spoke VCNs

> DRG created in the Hub

DRG attachments to:

> Hub VCN

> Flip Spoke VCN

> Skillup Spoke VCN

3. Proper Route Table Configuration

Route rules must be configured correctly:

> Hub route table: Routes to Flip and Skillup CIDRs via DRG

> Flip subnet route table: Route to Skillup CIDR via DRG

> Skillup subnet route table: Route to Flip CIDR via DRG

> Network Path Analyzer evaluates route tables first, so incorrect routing will fail the test.


4. Security Rules in Place

> Security must allow the tested traffic.

> Security Lists or NSGs must include:

* Ingress rules allowing traffic from source CIDR

* Egress rules allowing traffic to destination CIDR

* Protocol and port must match the analyzer test (e.g., TCP 22)

5. Valid Source and Destination Endpoints

Network Path Analyzer supports only specific endpoint types:

✅ Instance VNIC

✅ Instance private IP

✅ DRG attachment


6. Instances:

> Bastion Server:

<img width="1918" height="1075" alt="image" src="https://github.com/user-attachments/assets/3fbb3337-546b-4162-9430-d4f9c6923ac3" />

<img width="1919" height="1075" alt="image" src="https://github.com/user-attachments/assets/d6d2602d-f825-4caa-94d9-379ca766499d" />

> Flip App Server:

<img width="1919" height="1070" alt="image" src="https://github.com/user-attachments/assets/2018faeb-2b7b-4825-b313-4af82fae1ca7" />

<img width="1860" height="1064" alt="image" src="https://github.com/user-attachments/assets/fb38a11b-cf51-4b6c-9638-99ca6ca35811" />

> Skillup APP Server:

<img width="1800" height="859" alt="image" src="https://github.com/user-attachments/assets/a3f1ced6-3408-42c4-9ac1-879c8e736198" />

<img width="1908" height="861" alt="image" src="https://github.com/user-attachments/assets/deb19672-fb61-42aa-9cde-024eaa33a3b7" />


## Hub to Flip Network Path Analyzer:

<img width="1916" height="1064" alt="image" src="https://github.com/user-attachments/assets/b2ab1f31-a804-4818-a25f-3e368509bb70" />

<img width="1912" height="868" alt="image" src="https://github.com/user-attachments/assets/02d3e222-0d60-4cf7-a0f6-6368608806e3" />

### Forward path:

<img width="1917" height="1050" alt="image" src="https://github.com/user-attachments/assets/35d36f05-558a-4dda-a3cd-be16e73b4758" />

<img width="1913" height="1068" alt="image" src="https://github.com/user-attachments/assets/cf5dd310-bb13-44d1-806c-d58e6a55265f" />

### Backward Path:

<img width="1904" height="841" alt="image" src="https://github.com/user-attachments/assets/7886de59-4e15-46e8-8cf7-b2e52729129a" />

<img width="1912" height="849" alt="image" src="https://github.com/user-attachments/assets/5e704837-afe2-4b9c-b80d-4d402ce3dd1f" />

<img width="1919" height="1073" alt="image" src="https://github.com/user-attachments/assets/143dc6ae-4742-40c4-9185-f86e7be65657" />

## Hub to Skillup network path analyzer:

<img width="1911" height="782" alt="image" src="https://github.com/user-attachments/assets/eda600dc-f233-4ad5-9c00-420e876e8df4" />

<img width="1917" height="855" alt="image" src="https://github.com/user-attachments/assets/1b44a39d-5469-4229-9577-38dc72a883b1" />

<img width="1896" height="841" alt="image" src="https://github.com/user-attachments/assets/e06d1904-8f44-4400-b412-504604d85d60" />

<img width="1903" height="855" alt="image" src="https://github.com/user-attachments/assets/96cc971c-5313-4539-9cc7-5e06bb875dbb" />

Backward path:

<img width="1919" height="859" alt="image" src="https://github.com/user-attachments/assets/63af38b6-7886-4ad6-99b3-a2976015bdaf" />

<img width="1892" height="857" alt="image" src="https://github.com/user-attachments/assets/eb056218-35e5-425c-9a1f-e3bdddbf7f80" />

## Flip to Skill Network path Analyzer:

<img width="1919" height="1068" alt="image" src="https://github.com/user-attachments/assets/e2ffedfb-8122-4561-b202-c2c30abab8e5" />

* Now click on Run Analysis:

<img width="1919" height="1077" alt="image" src="https://github.com/user-attachments/assets/90d04c12-cf4e-4858-b5b2-d1523d40fd15" />

* Forward Path:

<img width="1909" height="859" alt="image" src="https://github.com/user-attachments/assets/1b75e282-1360-4243-89c7-dcc8b581ed6e" />

<img width="1908" height="831" alt="image" src="https://github.com/user-attachments/assets/8a7b19a9-ad30-4145-904d-d9dc98d97ed4" />

* Backward path:

<img width="1918" height="871" alt="image" src="https://github.com/user-attachments/assets/e9d67e2b-60ea-4181-bdc1-93fe6de30d05" />

<img width="1914" height="871" alt="image" src="https://github.com/user-attachments/assets/8762bd85-f70d-4aad-bfad-09bdd3e6a971" />

